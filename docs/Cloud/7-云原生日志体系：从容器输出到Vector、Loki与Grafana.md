# 云原生日志体系：从容器输出到 Vector、Loki 与 Grafana

本地开发时，排查问题通常只需要在终端里看 `print()` 或 `logger` 的实时输出。但在容器化与 Kubernetes 生产环境中，服务分布在多台宿主机和多个随时销毁重建的 Pod 里，代码里写的输出语句不再停留在某一个终端窗口，而是会经过容器运行时、日志采集代理和集中式存储，最终汇入 Grafana 供检索与统计。

这一篇按“先用起来、再看底层、最后落回写代码”的顺序，把云原生日志体系的核心原理与操作方法串成一条完整链路：

1. **检索实践**：Grafana、Loki 与 LogQL 的真实分工，以及从“按词搜索”升级为可靠排障的六项检索习惯。
2. **底层链路**：一行标准输出如何依次经过容器运行时落盘与轮转（`docker logs` / `kubectl logs`）、Vector 采集管道、Loki 存储引擎到达 Grafana。
3. **源头规范**：普通文本日志与结构化 JSON 日志的物理区别，以及容器环境下编写业务日志的实用约束。

---

## 一、检索实践：Grafana、Loki 与 LogQL

日常排查线上异常，绝大多数操作发生在 Grafana 左侧菜单的 **Explore（探索）** 面板：顶部选中 Loki 数据源，右上角先框定时间范围，然后在查询框输入 LogQL 过滤日志。

### 1. Grafana 与 Loki 的真实分工

**LogQL 是 Loki 原生定义的查询语言，并非 Grafana 专属，Grafana 也不会把 LogQL 翻译成正则。**

二者的关系类似于数据库引擎与图形客户端：
- **Loki**：日志存储与查询引擎，负责解析 LogQL 语法、检索标签索引、从存储中拉取数据块、执行过滤与聚合计算，通过 HTTP API 返回结果。
- **Grafana**：无状态可视化前端与查询代理。图形化点选模式（Builder）仅负责把下拉框拼成合法的 LogQL 字符串；点击运行后，Grafana 将该 LogQL 原样转发给 Loki HTTP API，再把返回的 JSON 渲染为日志列表或折线图。

即便不打开 Grafana，也可以直接用 `curl` 或官方命令行工具 `logcli` 向 Loki 发起完全一致的查询：

```bash
# 直接调用 Loki HTTP API 执行范围查询
curl -G -s "http://loki:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={namespace="ai-prod", app="infer-service"} |= "CUDA out of memory"' \
  --data-urlencode 'limit=50'

# 使用官方命令行工具 logcli
logcli query '{namespace="ai-prod", app="infer-service"} |= "CUDA out of memory"' --since=15m
```

### 2. LogQL 的两段式结构

一条标准 LogQL 日志查询分为左右两段，语法直觉与 Linux 的“先定位文件，再管道 `grep`”一致：

```logql
{namespace="ai-prod", app="infer-service"} |= "CUDA out of memory" != "healthcheck" |~ "req-[0-9]+"
```

- **第一段：流选择器（Stream Selector，`{...}`）**
  基于元数据标签定位目标日志流。Loki 强制要求至少指定一个标签匹配条件，防止单次查询触发全集群无界扫描。支持精确匹配（`=`）、不等（`!=`）、正则匹配（`=~`）与正则排除（`!~`）。
- **第二段：日志管道（Log Pipeline）**
  对流选择器圈定出来的日志按从左到右的顺序逐行处理：
  - 行过滤算子：`|= "子串"`（包含）、`!= "子串"`（排除）、`|~ "正则"`（正则匹配）、`!~ "正则"`（正则排除）；
  - 结构化解析算子：`| json`、`| logfmt`、`| pattern`，用于将单行日志解析为字段，随后可对提取出的数值或枚举字段继续做比较过滤（例如 `| json | level="error" | latency_ms > 1000`）。

### 3. 从“按词搜索”到可靠排障：六项核心检索习惯

仅会填写 `namespace`、`app` 和关键词，在真实线上排障中很容易踩中漏判、截断、超时和时区错位等陷阱。建立以下六个习惯能解决绝大多数问题：

#### （1）先查元数据索引，空结果必做裸探针
搜索 `{namespace="prod", app="infer"} |= "timeout"` 返回 0 条时，不能直接得出“未发生超时”的结论。空结果存在三种不同成因：目标词确实未出现、标签名变更（如 `app` 改成了 `service_name`），或者该时间窗内日志采集本身已断流。

- **元数据查流**：Loki 除了查正文的 `/loki/api/v1/query_range`，还提供元数据接口 `/loki/api/v1/labels`、`/loki/api/v1/label/<name>/values` 和 `/loki/api/v1/series?match[]={namespace="prod"}`，用于确认当前时间窗内实际存在哪些活跃标签组合。
- **空结果裸探**：带关键词查不到数据时，立即去掉关键词、仅保留 `{namespace="prod", app="infer"}` 查 1 条记录，先确认该服务在这段时间窗口内确实有日志入库。

#### （2）盯紧 `limit` 截断边界与查询方向
日志系统为保护服务端内存，均设有单次返回条数硬上限（Loki 常见默认上限为 1000 或 2000 条）。
- 只要返回条数恰好等于上限，说明结果已被静默截断，当前看到的只是窗口一端的局部切片，必须缩小时间窗或补充过滤条件。
- Loki 默认按 `backward`（从结束时间往前倒取最新 N 条）返回。若窗口后半段被高频心跳日志塞满，倒序查询会漏掉前半段的故障起点；此时需切换为 `forward`（正序从开头取）或将时间窗二分逼近。

#### （3）长时段先用指标聚合找山峰，再缩窗拉原文
排查“过去 24 小时或 7 天内何时出现报错”时，直接在大时间窗里拉取原始日志极易超时或只拿到末尾几分钟。LogQL 支持将日志流直接聚合为时序指标（Metric Query）：

```logql
# 按 Pod 统计每 5 分钟内出现超时的次数，先画曲线定位异常时刻
sum by (pod) (count_over_time({namespace="ai-prod", app="infer-service"} |= "timeout" [5m]))
```

通过折线图确定异常发生在 `14:23` 后，再把时间窗精准缩窄到 `14:22 ~ 14:24` 拉取原文细节。对于没有明显报错词的长时间状态变化，可按固定时间步长分段抽样，避免全量拉取。

#### （4）控制管道执行顺序：先字节过滤，后结构化解析
LogQL 管道从左到右流式执行，算子开销差异明显：`|= / !=`（底层走字节块扫描，开销最低）`<` `|~ / !~`（正则匹配）`<` `| json / | logfmt`（逐行词法解析，CPU 开销最高）。

```logql
# 推荐：先用廉价字符串过滤剪掉 99.9% 的无关行，最后再解析 JSON
{app="infer-service"} |= "timeout" != "healthcheck" | json | latency_ms > 1000

# 避免：先对全部日志逐行解析 JSON，再做文本匹配
{app="infer-service"} | json | latency_ms > 1000 |= "timeout"
```

此外，`| json` 会将解析出来的键并入结果的标签集合中，从而改变原始日志流的标签签名；需要严格保留原始流标识做分组配对时，初筛阶段应尽量保持纯行过滤。

#### （5）核对双时间错位，锁定同一生产者看上下文
每一条进入 Loki 的日志包含两个独立的时间与归属维度：
- **采集时间 vs 正文时间**：左侧列展示的是日志被容器运行时或采集器读到的时间戳（Grafana 通常按浏览器本地时区 `+08:00` 渲染）；日志正文内程序自己打印的时间往往取决于容器镜像内时区（很多基础镜像未配置 `TZ`，默认输出无时区标记的 UTC 时间，与北京时间相差 8 小时），或在磁盘积压时晚于实际发生时间。排查跨服务因果时需先核对两边是否存在 8 小时偏移。
- **锁定同一生产者（Producer）**：同一个 `app` 下可能运行多个 Pod 或多个进程文件。在 Grafana 中通过单行悬停菜单的 **Show context** 查看报错前后若干行上下文时，底层即按同一 `stream`（同一 `pod`、`container` 或同一宿主机与日志文件路径）展开邻行，避免把不同实例的交错日志混为一谈。

#### （6）利用单一环境内的三层日志落点互补兜底
即使在同一套 Kubernetes 集群中，日志也分布在三个物理层级，Loki 查不到数据时应按需切换通道：

| 层级 | 访问方式 | 优势 | 局限 |
| :--- | :--- | :--- | :--- |
| **集中存储层（Loki）** | Grafana / HTTP API / `logcli` | 保留周期长（天/周级）、支持跨多 Pod 聚合与指标统计 | 存在秒级采集延迟；采集器故障或未接入服务时会缺失 |
| **节点实时标准输出** | `kubectl logs` / `docker logs` | 零采集延迟；`kubectl logs -p`（`--previous`）可直接查看刚刚 OOM 或崩溃退出的上一个容器遗言 | 受本地日志轮转上限约束；Pod 销毁重建后历史文件随即被清理 |
| **容器内应用自落盘文件** | 进入容器查看应用日志目录（`.log` / `.gz`） | 部分 C++/Java 模块自行按天或按大小切片压缩，即使标准输出已轮转冲掉，归档文件可能仍保留 | 未挂载持久化卷（PVC）时，随 Pod 销毁一并丢失 |

---

## 二、全链路原理：一行标准输出如何流向 Grafana

业务代码执行 `print("step=100, loss=0.42")` 或 `logger.error(...)` 后，这条日志在到达 Grafana 网页之前，依次经过四个接力环节：

```text
业务进程：向标准输出 fd=1 (stdout) 或标准错误 fd=2 (stderr) 写入带换行符的字节流
  │
  ▼
[第 1 棒：容器运行时 (Docker / containerd) + 宿主机磁盘]
  │  截获进程 stdout/stderr 管道，附加时间戳后按行写入宿主机本地文件，并由轮转机制控制磁盘上限
  │    - Docker:     /var/lib/docker/containers/<ID>/<ID>-json.log
  │    - Kubernetes: /var/log/pods/<ns>_<pod>_<uid>/<container>/0.log
  ▼
[第 2 棒：Vector (以 DaemonSet 运行在每台宿主机上的采集与清洗代理)]
  │  只读挂载宿主机 /var/log/pods/，持续追踪新增日志行
  │  执行：读取 -> 拆包与多行合并 -> 附加 K8s 元数据标签 -> 过滤/脱敏 -> 批量推送
  ▼
[第 3 棒：Loki (集中式日志存储与查询引擎)]
  │  仅为元数据标签（Labels）构建轻量索引；日志正文按流压缩为大块（Chunks）写入对象存储（S3 / MinIO）
  ▼
[第 4 棒：Grafana (可视化控制台与查询代理)]
     接收用户 LogQL -> 转发给 Loki HTTP API -> Loki 查索引并并发解压扫描 Chunks -> Grafana 渲染展示
```

### 第 1 棒：容器运行时落盘、`docker logs` 与日志轮转

容器内部并没有内置日志服务器。在 Linux 进程视角下，所有控制台打印最终都写入文件描述符 `1`（`stdout`）或 `2`（`stderr`）。

- **单机 Docker**：`dockerd` 启动容器时接管其 `stdout/stderr` 管道，默认使用 `json-file` 日志驱动，为每一行输出套上一层包含时间戳和流类型的 JSON 外壳，写入宿主机的 `/var/lib/docker/containers/<容器ID>/<容器ID>-json.log`。执行 `docker logs` 时，Docker 守护进程直接读取宿主机上的该文件。
- **Kubernetes（CRI / containerd）**：节点上的 `containerd` 接管容器标准输出，以 CRI 文本格式（`<时间戳> <stdout|stderr> <F|P> <日志正文>`，其中 `F` 表示完整行、`P` 表示超长行分片）写入宿主机的 `/var/log/pods/<namespace>_<pod>_<uid>/<container>/0.log`，并在 `/var/log/containers/` 下建立指向它们的软链接。执行 `kubectl logs` 时，请求经 `kube-apiserver` 转给对应节点上的 `kubelet`，由 `kubelet` 读取宿主机上的该日志文件并返回。

**日志轮转（Log Rotation）**的物理原因在于宿主机磁盘空间有限，失控的报错循环足以在短时间内塞满根分区导致整台节点宕机。轮转机制类似换本记账：当当前文件达到体积上限，系统将其重命名归档（常伴随 `.gz` 压缩）并新建空文件继续写入；当历史归档份数超过上限，自动删除最旧的一份。

| 对比维度 | 单机 Docker | Kubernetes（CRI / containerd） |
| :--- | :--- | :--- |
| **写日志主体** | `dockerd`（默认 `json-file` 驱动） | `containerd` / `CRI-O` |
| **执行轮转主体** | `dockerd` 自身 | **`kubelet`** |
| **核心轮转配置** | `/etc/docker/daemon.json` 中的 `log-opts.max-size` 与 `max-file`（详见第 3 篇） | `kubelet` 配置参数 `containerLogMaxSize`（默认 `10Mi`）与 `containerLogMaxFiles`（默认 `5`） |
| **默认保留上限** | 未配置时无上限，需手动设置护栏 | 默认单容器最多约 `50Mi`（`10Mi × 5`） |

由此直接推导出集中式日志系统的必要性：宿主机上的容器日志仅仅是**短期本地暂存**——高并发服务几分钟就会把 50MB 轮转刷空，且 Pod 一旦滚动更新或 OOM 重建，宿主机上的旧日志文件也会随之回收；多副本部署时更无法逐个 Pod 人工排查。

### 第 2 棒：Vector 采集与清洗管道

为了在本地日志文件被轮转或清理之前把日志实时抽走，集群通常采用 **Vector**（Datadog 开源、Rust 编写，同生态位工具还有 Fluent Bit、Grafana Alloy、Filebeat）作为日志采集代理。

#### 1. 在 Kubernetes 中的两种采集形态
- **节点级 DaemonSet（标准主流，覆盖 95% 场景）**：如第 4 篇所述，`DaemonSet` 保证每台 Worker 节点精确运行 1 个 Vector Pod。该 Pod 通过 `hostPath` 只读挂载宿主机的 `/var/log/pods`，无需侵入业务代码即可统一采集本机所有容器的标准输出。
- **Pod 内 Sidecar 边车容器（特殊兜底）**：当老旧应用无法修改代码、只能将日志写入容器内部文件（如 `/app/logs/biz.log`）而未打到 `stdout` 时，可在同一 Pod 中增加一个日志采集 Sidecar 容器，通过 `emptyDir` 共享日志目录完成转发。

#### 2. DAG 管道模型：`Sources -> Transforms -> Sinks`
Vector 的核心抽象是一张有向无环图，将采集、加工与投递解耦为三个阶段：

```yaml
# 1. Sources（输入源）：追踪宿主机容器日志并自动补全 K8s 元数据
sources:
  k8s_logs:
    type: kubernetes_logs

# 2. Transforms（转换层）：使用内置 VRL 脚本解析结构、过滤噪音与脱敏
transforms:
  clean_logs:
    type: remap
    inputs: ["k8s_logs"]
    source: |
      parsed, err = parse_json(.message)
      if err == null {
        . = merge(., parsed)
      }
      # 脱敏敏感令牌
      .message = replace(string!(.message), r'token=[A-Za-z0-9._-]+', "token=***")

# 3. Sinks（输出端）：批量压缩推送至 Loki（也可同时分流归档至 S3）
sinks:
  to_loki:
    type: loki
    inputs: ["clean_logs"]
    endpoint: "http://loki-gateway.monitoring.svc:80"
    labels:
      namespace: "{{ kubernetes.pod_namespace }}"
      app: "{{ kubernetes.pod_labels.app }}"
      pod: "{{ kubernetes.pod_name }}"
```

#### 3. 采集代理在底层解决的四类工程问题
- **抗轮转与断点续读（inode + Checkpoint）**：Vector 在本地持久化每个文件的读取字节偏移量（offset），并追踪 Linux 文件系统的 **inode 号**而非文件名。当 `kubelet` 将 `0.log` 重命名为 `0.log.1` 并新建 `0.log` 时，Vector 会先把旧 inode 末尾残余内容读完，再无缝切换到新 inode，避免丢行或重复读。
- **多行合并（Multiline）**：容器运行时按换行符 `\n` 切分日志，多行异常堆栈会被拆碎成多条孤立记录。Vector 可按起始正则规则（如“不以时间戳开头的行归并到上一条”）将其重新拼接为完整事件。
- **外层信封拆包**：容器运行时写入的 CRI 头部或 Docker `json-file` 外壳由采集层拆解，避免在最终入库的正文里套出多层转义 JSON。
- **背压与缓冲（Buffer）**：当下游 Loki 临时重启或网络抖动时，Vector 在内存或本地磁盘队列中暂存批次并指数退避重试，既不阻塞上游业务进程写日志，也降低丢数据风险。

### 第 3 棒：Loki 的存储与索引权衡

传统日志方案（以 Elasticsearch 为代表的 ELK 栈）像搜索引擎一样，对每一条日志正文中的每一个单词进行分词并建立**全文倒排索引**。其优势是任意冷门词均可毫秒级检索，但代价是索引体积常与原始日志持平甚至更大，长期占用高昂的内存与 SSD 资源。

Loki 的核心设计基于一个现实观察：**绝大多数日志写入后永远不会被查询，排障时通常已知发生的大致时间范围和所属服务。**

因此 Loki 采取了与 Prometheus 同源的轻量索引策略——**不对日志正文建索引，只对元数据标签（Labels）建极小的索引**：

| 对比维度 | Elasticsearch（全文倒排索引） | Loki（仅索引 Labels + 压缩块扫描） |
| :--- | :--- | :--- |
| **索引对象** | 日志正文中的全部词条 | 仅元数据标签（如 `namespace`、`app`、`pod`） |
| **正文存储方式** | 存在高配 SSD 节点的分片索引中 | 同一组标签的日志拼成一条 Stream，高压缩比压成几 MB 的 **Chunk**，直接存入廉价对象存储（S3 / MinIO） |
| **查询执行方式** | 查倒排索引直接命中文档 ID | 先查小索引定位时间窗内对应的几个 Chunk，再并发拉取、在内存中边解压边流式扫描匹配 |
| **成本与运维复杂度** | 内存与磁盘开销大，集群运维重 | 存储与内存开销通常仅为 ELK 的 1/5 ~ 1/10，深度适配对象存储 |

#### 由此推导出的头号约束：严禁高基数标签（High Cardinality）
在 Loki 中，每一组唯一的标签键值对组合构成一条独立的**日志流（Log Stream）**，对应一条索引条目和独立切分的 Chunk。
- **低基数标签（适合放入 Label）**：取值枚举有限的维度，如 `namespace`、`app`、`container`、`cluster`、`env`。组合总数通常在数百到数千量级。
- **高基数维度（严禁放入 Label）**：取值近乎无限的字段，如 `user_id`、`request_id`、`trace_id`、`client_ip`、耗时数值。一旦设为 Label，每条日志都会分裂出一条独立 Stream，瞬间造成索引爆炸、内存中碎片 Chunk 泛滥引发 OOM，同时推高对象存储请求次数。
- **正确归宿**：高基数字段应保留在日志正文的 JSON 字段中，或在 Loki 3.x 中放入 **Structured Metadata（结构化元数据）**——它随 Chunk 一并压缩存储、不进入索引，既避免基数爆炸，又支持在检索阶段高效过滤。

### 第 4 棒：Grafana 与可观测性三支柱

Grafana 本身不存储监控或日志数据，仅保留一份轻量数据库记录仪表盘配置、数据源连接和用户权限。在云原生**可观测性三支柱（Observability）**体系中，Grafana 充当统一入口，将三类后端信号通过同一套 Kubernetes 标签体系（`namespace`、`app`、`pod`）关联起来：

1. **Metrics（指标，Prometheus）**：回答“系统宏观状态如何”——如 CPU/GPU 利用率、QPS、P99 延迟、错误率趋势。
2. **Logs（日志，Loki）**：回答“具体发生了什么事件”——某次请求报错的入参、堆栈与上下文。
3. **Traces（链路追踪，Tempo / Jaeger）**：回答“请求在微服务间卡在了哪一跳”——单个 `trace_id` 跨 A -> B -> C 服务的调用树与各段耗时。

典型的联动排障路径是：在 Grafana Dashboard 上看到 Prometheus 曲线显示某 Pod 在 `14:23` 内存飙升并重启，直接点击下钻（Drilldown）到 Loki，沿用相同的 `{namespace, pod}` 与时间窗口读取该 Pod 重启前的报错日志。

---

## 三、从源头写好日志：普通日志 vs JSON 日志与编码规范

理解后端链路后，在业务代码层面只需调整少量输出习惯，即可大幅降低采集解析复杂度并提升检索效率。

### 1. 物理本质：普通日志与 JSON 日志的区别

在操作系统 `stdout` 管道的视角下，普通日志与 JSON 日志没有底层协议差异，**物理上全部是业务进程写入的、以换行符 `\n` 结尾的单行纯文本字符串**：

```python
# 普通日志（非结构化）：面向人眼阅读的自由句子
print(f"2026-12-01 14:20:01 ERROR infer failed! uid={uid}, cost={latency}ms, err={e}")

# JSON 日志（结构化）：将字典序列化为单行 JSON 字符串打印到 stdout
import json
print(json.dumps({
    "ts": "2026-12-01T14:20:01+08:00",
    "level": "ERROR",
    "uid": uid,
    "latency_ms": latency,
    "msg": "infer failed",
    "err": str(e),
}, ensure_ascii=False))
```

实际工程中无需手写 `json.dumps`，而是通过日志库配置序列化格式（例如 Python 的 `structlog` 或 `loguru.add(sys.stdout, serialize=True)`，Go 的 `log/slog` JSONHandler），调用侧依然写 `logger.error("infer failed", uid=uid, latency_ms=latency)`，底层自动输出单行 JSON。

线上服务普遍优先采用结构化 JSON 日志，核心原因有三点：
1. **机器解析确定，告别脆弱正则**：普通日志想筛选“耗时大于 1000ms 的报错”，必须依赖易碎的正则 `cost=(\d+)ms`，上游稍改措辞（如 `cost: 1.4s`）即静默失效；JSON 日志自带固定键名与数值类型，Loki 直接通过 `| json | latency_ms > 1000` 完成精确数值比较与统计。
2. **根治多行报错栈被切碎的问题**：容器运行时和采集器严格按 `\n` 切分单条日志。普通日志抛出 Python `Traceback` 或 Java 堆栈时自带十几处真实换行，会被切碎成十几条孤立日志；JSON 序列化会将字段值内部的换行转义为字面字符 `\n`，整段堆栈在 `stdout` 中严格只占一行，采集零失真，在 Grafana 中展开时自动还原为多行排版。
3. **便于管道半路治理**：字段名固定后，Vector 可直接按字段名完成脱敏、丢弃低级别调试日志或提取统计维度，无需靠正则猜测文本结构。

> **区分两个易混概念**：
> - **运行时外层信封 ≠ 业务 JSON 日志**：Docker 默认 `json-file` 驱动会把普通 `print("hello")` 包装成 `{"log":"hello\n","stream":"stdout","time":"..."}`。这只是运行时的外层信封，拆开后里面的正文依然是非结构化普通文本。
> - **logfmt 中间形态**：Go 与云原生组件常输出 `ts=... level=error uid=10086 latency_ms=1420 msg="infer failed"` 格式（Loki 支持 `| logfmt` 解析）。它比 JSON 少引号、更适合终端直读，但表达嵌套对象和多行异常栈的能力弱于 JSON。

### 2. 容器环境下编写日志的五条实践规范

1. **优先输出到 `stdout / stderr`，不自行管理容器内文件轮转**
   将日志直接交由容器运行时落盘、由 `kubelet` 负责轮转、由 `DaemonSet` 统一采集，避免业务进程写爆容器可写层或引入额外的卷挂载与 Sidecar 维护成本。
2. **Python 容器务必关闭标准输出缓冲**
   Python 在非交互式终端（容器后台）运行时，默认对 `stdout` 开启块缓冲（攒满缓冲区才刷新），经常导致程序运行许久或 OOM 崩溃后 `kubectl logs` 与 Grafana 里依然一片空白。部署时应在 `Dockerfile` 或 Deployment 环境变量中显式设置 `PYTHONUNBUFFERED=1`（或以 `python -u` 启动）。
3. **关键链路携带全链路标识（`request_id` / `trace_id`）**
   线上服务多请求并发执行，不同请求的日志会交错输出。在入口处生成唯一请求 ID 并贯穿整个调用链，排障时仅需 `{app="..."} |= "<request_id>"` 即可把该次请求的完整执行轨迹抽成一条连续时间线。
4. **统一带时区的时间戳格式**
   日志正文中的时间戳统一采用 ISO-8601 格式并显式携带时区后缀（如 `2026-12-01T14:20:01.123+08:00` 或末尾带 `Z` 的 UTC），避免无年份或无时区前缀在跨环境排查时引发 8 小时错位。
5. **严控高频路径日志级别，防止刷屏打爆轮转与采集带宽**
   避免在推理/计算内层循环或高频心跳回调中保留 `INFO` / `DEBUG` 级别打印。正常路径在关键状态跃迁点输出 `INFO`，可恢复异常输出 `WARN`，失败路径输出 `ERROR` 并附带上下文入参与堆栈，调试细节放在 `DEBUG` 并通过环境变量按需开启。
