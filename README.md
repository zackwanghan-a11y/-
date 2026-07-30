# 智扫机器人智能客服 Agent

这是一个基于 **LangChain + RAG + ReAct Agent + Streamlit** 开发的扫地机器人智能客服项目。

项目将产品资料、用户使用记录、天气信息等能力封装成工具，由 Agent 根据用户问题自主判断需要调用哪些工具，最后生成知识问答、使用建议或个人月度报告。

> 当前项目定位：用于学习和验证 Agent 产品开发流程的 MVP（最小可行产品），部分用户、位置和天气数据仍为模拟数据。

---

## 目录

- [一、这个产品解决什么问题](#一这个产品解决什么问题)
- [二、核心功能](#二核心功能)
- [三、整体开发思路](#三整体开发思路)
- [四、系统架构](#四系统架构)
- [五、三条核心业务流程](#五三条核心业务流程)
- [六、项目目录与代码职责](#六项目目录与代码职责)
- [七、重要代码与函数](#七重要代码与函数)
- [八、配置之间如何联动](#八配置之间如何联动)
- [九、本地安装与运行](#九本地安装与运行)
- [十、测试方式](#十测试方式)
- [十一、常见错误](#十一常见错误)
- [十二、当前已知问题](#十二当前已知问题)
- [十三、产品经理视角下的迭代路线](#十三产品经理视角下的迭代路线)
- [十四、学习本项目的推荐顺序](#十四学习本项目的推荐顺序)

---

## 一、这个产品解决什么问题

普通大模型虽然可以回答常识问题，但它并不知道企业内部的产品资料，也无法直接读取用户的真实使用记录。

本项目通过三类能力解决这个问题：

| 用户需求 | 产品能力 | 技术实现 |
|---|---|---|
| 咨询选购、故障、维护问题 | 专业知识问答 | RAG 检索知识库 |
| 询问天气对机器人使用的影响 | 环境建议 | 位置工具 + 天气工具 |
| 查询个人使用情况 | 个性化报告 | 用户 ID + 月份 + 外部 CSV 数据 |

从产品角度看，它不是“只有一个聊天框的大模型”，而是一个能够：

1. 理解用户意图；
2. 判断缺少什么信息；
3. 选择对应工具；
4. 获取业务数据；
5. 根据不同场景组织回答的智能客服系统。

---

## 二、核心功能

### 1. 扫地机器人专业问答

用户可以询问：

- 小户型如何选择扫地机器人；
- 机器人迷路应该如何处理；
- 拖布应该多久清洗一次；
- 潮湿天气是否适合使用扫拖功能；
- 常见故障和维护方式。

系统会从 `data/` 中检索相关资料，再让大模型基于资料回答。

### 2. 天气与使用建议

Agent 可以先获取用户城市，再查询该城市天气，并结合 RAG 中的产品知识给出使用或保养建议。

> 当前 `get_user_location()` 与 `get_weather()` 使用模拟数据，还没有连接真实定位服务和天气 API。

### 3. 用户使用报告

当用户要求生成个人使用报告时，Agent 会按照固定流程执行：

1. 获取用户 ID；
2. 获取报告月份；
3. 切换到报告模式；
4. 查询用户外部使用记录；
5. 使用报告 Prompt 生成 Markdown 报告。

---

## 三、整体开发思路

本项目采用“分层 + 工具化”的方式开发。

| 层级 | 产品含义 | 代码位置 |
|---|---|---|
| 交互层 | 用户在哪里使用产品 | `app.py` |
| Agent 决策层 | 判断意图并决定下一步 | `agent/react_agent.py` |
| 工具层 | 提供可以被 Agent 调用的业务能力 | `agent/tools/agent_tools.py` |
| 中间件层 | 监控执行、记录日志、切换业务模式 | `agent/tools/middleware.py` |
| RAG 服务层 | 检索资料并生成专业回答 | `rag/` |
| 模型层 | 创建聊天模型和向量模型 | `model/factory.py` |
| 配置层 | 管理可变的产品参数 | `config/` |
| Prompt 层 | 管理客服规则和回答策略 | `prompts/` |
| 基础设施层 | 路径、日志、文件、配置加载 | `utils/` |
| 数据层 | 产品知识和用户使用记录 | `data/` |

这种设计的好处是：以后更换模型、修改提示词、增加工具或者调整检索参数时，不需要重写整个项目。

---

## 四、系统架构

```mermaid
flowchart LR
    U["用户"] --> UI["Streamlit 网页<br/>app.py"]
    UI --> A["ReAct Agent<br/>agent/react_agent.py"]

    A --> M["Middleware<br/>日志、监控、Prompt 切换"]
    A --> T["Agent Tools<br/>业务工具集合"]

    T --> R["RAG 问答服务"]
    T --> W["位置与天气工具"]
    T --> E["用户外部数据工具"]

    R --> V["Chroma 向量库"]
    R --> LLM["聊天模型"]
    V --> EMB["Embedding 模型"]

    C["config/*.yml"] --> A
    C --> R
    C --> V
    C --> E

    P["prompts/*.txt"] --> M
    P --> R

    D["data/ 产品资料"] --> V
    CSV["records.csv"] --> E
```

可以把整个项目理解为一家公司：

- `app.py` 是客服接待窗口；
- `ReactAgent` 是客服主管，负责判断该找谁处理；
- `agent_tools.py` 是不同业务部门；
- `middleware.py` 是质检、监控和流程管理部门；
- `rag/` 是产品知识中心；
- `config/` 是后台产品配置；
- `prompts/` 是客服话术和业务规则；
- `logs/` 是客服执行记录。

---

## 五、三条核心业务流程

### 1. 知识库建立流程（离线流程）

该流程通常在新增或更新产品资料后执行，不需要用户每次提问都重新执行。

```mermaid
flowchart LR
    A["TXT / PDF 产品资料"] --> B["文件加载"]
    B --> C["MD5 判断是否已处理"]
    C -->|新文件| D["文本分片"]
    C -->|已处理| X["跳过"]
    D --> E["Embedding 转为向量"]
    E --> F["写入 Chroma"]
    F --> G["保存 MD5"]
```

对应入口：

```powershell
python .\rag\vector_store.py
```

### 2. 普通知识问答流程（在线流程）

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as Streamlit
    participant A as Agent
    participant T as rag_summarize 工具
    participant V as Chroma
    participant L as 大模型

    U->>UI: 输入产品问题
    UI->>A: execute_stream(query)
    A->>T: 调用 RAG 工具
    T->>V: 检索最相关的 k 个片段
    V-->>T: 返回参考资料
    T->>L: 问题 + 参考资料
    L-->>T: 专业回答
    T-->>A: 工具结果
    A-->>UI: 最终回答
    UI-->>U: 流式显示
```

### 3. 用户报告流程

```mermaid
flowchart TD
    A["用户要求生成报告"] --> B["get_user_id"]
    B --> C{"用户是否指定月份"}
    C -->|否| D["get_current_month"]
    C -->|是| E["使用用户指定月份"]
    D --> F["fill_context_for_report"]
    E --> F
    F --> G["Middleware 将 report 设为 True"]
    G --> H["动态切换 report_prompt.txt"]
    H --> I["fetch_external_data"]
    I --> J{"是否找到记录"}
    J -->|是| K["生成个性化 Markdown 报告"]
    J -->|否| L["提示该月份没有数据"]
```

这里的关键不是“多写了一个 Prompt”，而是建立了一条受控业务流程，确保报告生成前必须先获得用户和月份数据。

---

## 六、项目目录与代码职责

```text
Agent项目/
├─ app.py                         # Streamlit 网页入口
├─ agent/
│  ├─ react_agent.py             # 正式 Agent 组装与流式执行
│  └─ tools/
│     ├─ agent_tools.py           # Agent 可以调用的业务工具
│     └─ middleware.py            # 工具监控、模型日志、动态 Prompt
├─ rag/
│  ├─ vector_store.py            # 知识入库、分片、向量存储和检索
│  └─ rag_service.py             # RAG 检索与回答生成
├─ model/
│  └─ factory.py                 # 聊天模型与 Embedding 模型工厂
├─ utils/
│  ├─ path_tool.py               # 统一项目绝对路径
│  ├─ config_handler.py          # 加载 YAML 配置
│  ├─ prompt_loader.py           # 加载 Prompt 文本
│  ├─ file_handler.py            # TXT/PDF 加载、MD5、文件扫描
│  └─ logger_handler.py          # 控制台和文件日志
├─ config/
│  ├─ rag.yml                    # 模型名称
│  ├─ chroma.yml                 # 向量库和文本分片配置
│  ├─ prompts.yml                # Prompt 文件路径
│  └─ agent.yml                  # 外部数据路径
├─ prompts/
│  ├─ main_prompt.txt            # 普通客服模式 Prompt
│  ├─ rag_summarize.txt          # RAG 总结 Prompt
│  └─ report_prompt.txt          # 报告模式 Prompt
├─ data/
│  ├─ *.txt / *.pdf              # 产品知识资料
│  └─ external/records.csv       # 用户月度使用记录
├─ chroma_db/                    # 本地持久化向量数据库
├─ logs/                         # 运行日志
├─ md5.text                      # 已入库文件的 MD5
└─ README.md
```

### `app.py`：用户界面

主要职责：

- 创建网页标题和聊天输入框；
- 使用 `st.session_state` 保存页面状态；
- 接收用户问题；
- 调用 `ReactAgent.execute_stream()`；
- 使用 `write_stream()` 流式显示回答。

产品理解：它只负责“接待和展示”，不应该放复杂的业务判断。

### `agent/react_agent.py`：系统总调度

主要职责：

- 注册 Agent 可以使用的工具；
- 注册中间件；
- 使用 `create_agent()` 组装完整 Agent；
- 将用户问题包装成消息；
- 流式返回 Agent 执行结果。

产品理解：它是项目的“大脑和调度中心”，但具体业务能力来自工具。

### `agent/tools/agent_tools.py`：业务能力中心

主要职责：

- 将 Python 函数通过 `@tool` 变为 Agent 工具；
- 封装 RAG、天气、位置、用户和报告数据能力；
- 读取 `records.csv`；
- 根据用户 ID 和月份筛选记录。

产品理解：每一个 Tool 都可以看成一个独立的产品能力或后台接口。

### `agent/tools/middleware.py`：流程治理

主要职责：

- 工具执行前后记录日志；
- 捕获工具异常；
- 在调用模型前记录消息状态；
- 根据 `report` 状态动态切换 Prompt。

产品理解：中间件不直接回答用户问题，而是保证执行过程可观察、可控制。

### `rag/vector_store.py`：知识库建设

主要职责：

- 扫描允许的 TXT/PDF 文件；
- 使用 MD5 避免重复入库；
- 将长文本切成较小片段；
- 调用 Embedding 模型将文本转为向量；
- 将向量持久化到 Chroma；
- 创建检索器。

产品理解：这是“知识加工流水线”，决定系统能找到什么资料。

### `rag/rag_service.py`：专业问答服务

主要职责：

- 调用 Retriever 查找相关文档；
- 将文档整理成 `context`；
- 把用户问题和资料填入 Prompt；
- 调用聊天模型生成回答；
- 使用 `StrOutputParser` 转成普通字符串。

产品理解：这是“从资料到答案”的服务层。

### `model/factory.py`：模型供应商适配

主要职责：

- 创建 `ChatTongyi` 聊天模型；
- 创建 `DashScopeEmbeddings` 向量模型；
- 从 `config/rag.yml` 读取模型名称。

产品理解：未来更换模型时，应尽量集中修改这一层。

### `utils/`：公共基础能力

| 文件 | 作用 |
|---|---|
| `path_tool.py` | 将相对路径统一转换为基于项目根目录的绝对路径 |
| `config_handler.py` | 加载全部 YAML 配置，供其他模块使用 |
| `prompt_loader.py` | 根据配置读取三类 Prompt |
| `file_handler.py` | 加载 TXT/PDF、计算 MD5、扫描知识文件 |
| `logger_handler.py` | 将日志同时输出到控制台和 `logs/` |

### `config/`：产品参数后台

不改 Python 代码，也可以通过配置文件调整：

- 使用哪个模型；
- 每次检索几条资料；
- 每个文本片段多长；
- 知识库保存在哪里；
- Prompt 保存在哪里；
- 外部用户数据保存在哪里。

### `prompts/`：业务规则和客服话术

| Prompt | 使用场景 |
|---|---|
| `main_prompt.txt` | 普通客服和工具选择 |
| `rag_summarize.txt` | 根据问题与参考资料生成 RAG 回答 |
| `report_prompt.txt` | 根据用户记录生成个人报告 |

产品经理应重点参与 Prompt 设计，因为 Prompt 中实际包含了产品身份、能力边界、工具流程和输出规范。

---

## 七、重要代码与函数

### 1. `@tool`

```python
@tool(description="从向量存储中检索参考资料")
def rag_summarize(query: str) -> str:
    return rag.rag_summarize(query)
```

普通 Python 函数只能被代码直接调用。添加 `@tool` 后，LangChain 会读取：

- 工具名称；
- 工具说明；
- 参数名称和类型；
- 返回值类型。

大模型会根据这些信息判断何时调用该工具，以及应该传入什么参数。

因此，`description` 不是普通注释，而是 Agent 的“工具使用说明书”。

### 2. `create_agent()`

```python
self.agent = create_agent(
    model=chat_model,
    tools=self.tools,
    middleware=[
        monitor_tool,
        log_before_model,
        report_prompt_switch,
    ],
)
```

它将三部分组装起来：

- `model`：负责理解和生成；
- `tools`：负责获取外部信息和执行能力；
- `middleware`：负责监控和控制流程。

### 3. `generator_external_data()`

```python
def generator_external_data():
    with open(external_data_path, "r", encoding="utf-8-sig") as file:
        reader = csv.DictReader(file)
        for row in reader:
            yield row
```

这里使用 `yield`，表示它是一个生成器。

它不会一次性把整个 CSV 全部放入内存，而是每读取一行就返回一行。对于较大的外部数据文件，这种方式更节省内存。

### 4. `fetch_external_data()`

```python
if row["用户ID"] == user_id and row["时间"] == month:
```

该函数使用“用户 ID + 月份”作为联合查询条件，找到一条具体的用户月度记录，再整理成大模型容易理解的文本。

### 5. `monitor_tool()`

```python
result = handler(request)
```

`handler(request)` 才是真正执行工具的语句。

中间件的执行顺序是：

1. 读取工具名称和参数；
2. 记录调用日志；
3. 执行真实工具；
4. 根据工具名称更新状态；
5. 返回工具结果；
6. 出错时记录异常并继续抛出。

### 6. 动态 Prompt

```python
@dynamic_prompt
def report_prompt_switch(request: ModelRequest):
    is_report = request.runtime.context.get("report", False)

    if is_report:
        return load_report_prompts()

    return load_system_prompts()
```

这段代码让同一个 Agent 拥有两种业务模式：

- `report=False`：普通智能客服；
- `report=True`：个人报告生成器。

它体现了一个重要产品思想：不同业务场景应使用不同规则，而不是把所有要求堆在一个 Prompt 中。

### 7. LCEL 管道

```python
self.prompt_template | self.model | StrOutputParser()
```

可以从左到右理解：

```text
Prompt 模板
→ 填入用户问题和参考资料
→ 发送给大模型
→ 将模型消息转换为字符串
```

### 8. 文本分片

```python
RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=20,
)
```

- `chunk_size=200`：每个知识片段大约最多 200 个字符；
- `chunk_overlap=20`：相邻片段保留约 20 个字符重叠；
- 重叠可以降低一句话刚好被切断造成的语义损失。

### 9. MD5 去重

系统为每个知识文件计算 MD5，并记录到 `md5.text`。

如果文件内容没有变化，下一次执行入库时会直接跳过，避免同一份资料被重复写入向量库。

---

## 八、配置之间如何联动

### 模型配置

`config/rag.yml`

```yaml
chat_model_name: qwen3-max
embedding_model_name: text-embedding-v4
```

加载链路：

```text
config/rag.yml
→ utils/config_handler.py
→ model/factory.py
→ ChatTongyi / DashScopeEmbeddings
```

### 向量库配置

`config/chroma.yml`

```yaml
collection_name: agent
persist_directory: chroma_db
k: 3
data_path: data
md5_hex_store: md5.text
allow_knowledge_file_type: ["txt", "pdf"]
chunk_size: 200
chunk_overlap: 20
```

关键参数：

| 参数 | 产品含义 |
|---|---|
| `k` | 每次提供给模型的参考片段数量 |
| `chunk_size` | 每个知识片段的最大长度 |
| `chunk_overlap` | 相邻片段重叠长度 |
| `data_path` | 产品知识来源 |
| `persist_directory` | 本地向量库位置 |

### Prompt 配置

`config/prompts.yml`

```yaml
main_prompt_path: prompts/main_prompt.txt
rag_summarize_prompt_path: prompts/rag_summarize.txt
report_prompt_path: prompts/report_prompt.txt
```

加载链路：

```text
config/prompts.yml
→ utils/config_handler.py
→ utils/prompt_loader.py
→ RAG 服务或动态 Prompt 中间件
```

### 外部数据配置

`config/agent.yml`

```yaml
external_data_path: data/external/records.csv
```

加载链路：

```text
config/agent.yml
→ utils/config_handler.py
→ agent/tools/agent_tools.py
→ generator_external_data()
→ fetch_external_data()
```

---

## 九、本地安装与运行

以下命令适用于 Windows PowerShell。

### 1. 进入项目目录

```powershell
cd "D:\code\python\AIAgentStudy\Agent项目"
```

如果从 GitHub 克隆项目，则进入你实际保存项目的目录。

### 2. 创建虚拟环境

建议使用 Python 3.11 或 3.12。

```powershell
python -m venv .venv
```

### 3. 激活虚拟环境

```powershell
.\.venv\Scripts\Activate.ps1
```

如果 PowerShell 禁止执行激活脚本，可先在当前终端执行：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

然后重新激活虚拟环境。

### 4. 安装依赖

```powershell
python -m pip install --upgrade pip
python -m pip install streamlit langchain langchain-community langchain-chroma langchain-text-splitters langgraph chromadb dashscope pyyaml pypdf
```

主要依赖说明：

| 依赖 | 作用 |
|---|---|
| `streamlit` | 聊天网页 |
| `langchain` / `langgraph` | Agent、工具和中间件 |
| `langchain-chroma` / `chromadb` | 向量数据库 |
| `langchain-text-splitters` | 文本分片 |
| `dashscope` | 通义千问模型服务 |
| `pyyaml` | YAML 配置读取 |
| `pypdf` | PDF 文件解析 |

### 5. 配置通义千问 API Key

当前 PowerShell 窗口临时配置：

```powershell
$env:DASHSCOPE_API_KEY="你的 DashScope API Key"
```

检查环境变量是否存在：

```powershell
if ($env:DASHSCOPE_API_KEY) { "API Key 已配置" } else { "API Key 未配置" }
```

> 不要把真实 API Key 写入代码、README 或提交到 GitHub。

### 6. 首次建立知识库

```powershell
python .\rag\vector_store.py
```

成功后会产生或更新：

- `chroma_db/`：向量数据库；
- `md5.text`：已处理文件记录；
- `logs/`：运行日志。

如果新增了知识文件，也应再次执行该命令。

### 7. 启动 Streamlit 网页

```powershell
python -m streamlit run .\app.py
```

启动后浏览器通常会自动打开：

[http://localhost:8501](http://localhost:8501)

如果浏览器没有自动打开，可以手动访问该地址。

停止服务时，在运行服务的终端按：

```text
Ctrl + C
```

---

## 十、测试方式

建议按照从底层到上层的顺序测试。

### 1. 测试向量知识库

```powershell
python .\rag\vector_store.py
```

验证内容：

- TXT/PDF 是否能加载；
- 是否成功分片；
- 是否写入 Chroma；
- 再次执行时是否通过 MD5 跳过旧文件；
- 检索是否可以返回相关片段。

### 2. 测试 RAG 服务

```powershell
python .\rag\rag_service.py
```

验证内容：

- 是否能检索参考资料；
- Prompt 中的 `{input}` 和 `{context}` 是否正常填充；
- 模型是否基于资料生成回答。

### 3. 测试业务工具

```powershell
python .\agent\tools\agent_tools.py
```

验证内容：

- 是否能读取用户 ID；
- 是否能读取指定月份的 CSV 记录；
- 返回文本格式是否正常。

### 4. 测试 Agent

```powershell
python .\agent\react_agent.py
```

可以分别测试：

```text
小户型应该如何选择扫地机器人？
我所在城市的天气适合使用扫拖机器人吗？
请生成用户 1001 在 2025-01 的使用报告。
```

### 5. 测试完整网页

```powershell
python -m streamlit run .\app.py
```

观察：

- 用户问题能否显示；
- 回答能否流式输出；
- 刷新或重新运行后聊天记录是否正确；
- `logs/` 中是否记录工具调用过程。

---

## 十一、常见错误

### 1. 找不到配置文件

错误示例：

```text
FileNotFoundError: config.yaml
```

原因通常是使用了依赖当前运行目录的相对路径。

本项目通过 `utils/path_tool.py` 将路径统一转换为项目绝对路径。配置文件实际位于：

```text
config/rag.yml
config/chroma.yml
config/prompts.yml
config/agent.yml
```

### 2. `length_fuction` 参数错误

错误示例：

```text
unexpected keyword argument 'length_fuction'
```

正确拼写：

```python
length_function=len
```

### 3. 缺少 `pypdf`

错误示例：

```text
ImportError: `pypdf` package not found
```

解决：

```powershell
python -m pip install pypdf
```

### 4. 缺少 Streamlit

错误示例：

```text
No module named streamlit
```

解决：

```powershell
python -m pip install streamlit
```

### 5. 模型认证失败

先确认当前终端已经设置：

```powershell
$env:DASHSCOPE_API_KEY="你的 DashScope API Key"
```

关闭终端后，临时环境变量会失效，需要重新设置。

### 6. 当前月份查不到报告

目前 `records.csv` 中的数据月份为 **2025-01 至 2025-12**。

如果系统当前月份已经超出这个范围，而用户又没有指定月份，`get_current_month()` 会返回当前真实月份，导致查询不到记录。

测试报告时建议明确指定：

```text
请生成用户 1001 在 2025-01 的使用报告。
```

---

## 十二、当前已知问题

以下问题不影响理解整体架构，但建议在正式使用前修复。

### P0：聊天记录保存错误

`app.py` 当前保存用户消息时写成了字符串 `"prompt"`，而不是变量 `prompt`：

```python
{"role": "user", "content": "prompt"}
```

应该保存用户真实输入：

```python
{"role": "user", "content": prompt}
```

### P0：流式回答只保存了最后一块

当前代码使用：

```python
response_messages[-1]
```

如果回答由多个流式片段组成，历史记录只会保存最后一块；如果列表为空，还可能出现下标错误。

应将全部片段拼接后保存，并处理空结果。

### P1：网页历史不等于模型记忆

当前 `st.session_state` 只负责把历史消息显示在网页上。

`execute_stream()` 每次只向 Agent 传递当前问题，所以模型并没有收到完整对话历史，暂时不是真正的多轮对话。

### P1：位置和天气仍为模拟数据

当前：

- `get_user_location()` 随机返回城市；
- `get_weather()` 返回固定天气；
- `get_user_id()` 从 CSV 中随机选择用户。

正式产品需要接入真实用户登录信息、定位服务和天气 API。

### P1：存在两个 `react_agent.py`

项目根目录和 `agent/` 目录各有一个 `react_agent.py`。

`app.py` 实际使用：

```python
from agent.react_agent import ReactAgent
```

建议以 `agent/react_agent.py` 为唯一正式版本，避免后续修改错文件。

### P1：依赖版本尚未锁定

项目目前没有 `requirements.txt` 或 `pyproject.toml`。

不同时间安装的 LangChain 版本可能存在 API 差异。项目稳定后应生成并提交依赖版本文件。

### P2：工具函数中存在未完成的空函数

`utils/file_handler.py` 中仍有部分 `pass` 函数，例如：

```python
check_md5_hex()
get_file_md5()
check_md5()
```

目前主要 MD5 逻辑已经在其他函数或 `VectorStore.load_document()` 中实现。这些空函数应补充或删除，避免误导。

### P2：部分导入和代码重复

`utils/config_handler.py` 和 `agent/tools/middleware.py` 存在重复导入，可以整理以提升可读性。

### P2：品牌文案需要统一

`report_prompt.txt` 中仍包含课程或示例品牌文案。正式产品发布前，应替换为真实产品名称、报告标题和客服口吻。

---

## 十三、产品经理视角下的迭代路线

### 第一阶段：保证 MVP 稳定

目标：让演示流程稳定完成。

- 修复聊天记录保存；
- 合并完整流式回答；
- 删除重复 `react_agent.py`；
- 清理空函数和重复导入；
- 增加统一异常提示；
- 补充 `requirements.txt`。

验收标准：

- 专业问答、天气建议、个人报告三条流程都可以稳定运行；
- 页面不出现明显报错；
- 日志能定位每次工具调用。

### 第二阶段：把模拟能力换成真实服务

目标：从学习 Demo 变为可用产品。

- 接入真实登录用户 ID；
- 接入真实城市或用户地址；
- 接入天气 API；
- 将 CSV 替换为数据库或业务接口；
- 增加知识库后台更新机制。

验收标准：

- Agent 获取的是当前真实用户数据；
- 工具返回结果可追踪、可验证；
- 无数据时有明确的降级提示。

### 第三阶段：提升回答质量

目标：降低答非所问和错误调用工具的概率。

- 建立标准测试问题集；
- 测试不同 `k`、`chunk_size` 和 `chunk_overlap`；
- 为 RAG 回答增加资料来源；
- 优化工具 description；
- 为报告建立固定字段和评分规则；
- 增加敏感问题和能力边界。

建议关注的产品指标：

| 指标 | 说明 |
|---|---|
| 问题解决率 | 用户问题是否在一次会话中解决 |
| 检索命中率 | 找到的资料是否与问题相关 |
| 工具调用正确率 | Agent 是否选择了正确工具和参数 |
| 报告成功率 | 是否能成功获得数据并生成完整报告 |
| 平均响应时间 | 从提问到完成回答所需时间 |
| 无答案率 | 因资料或业务数据不足无法回答的比例 |

### 第四阶段：产品化和运营能力

目标：让产品可以持续维护和运营。

- 用户反馈入口；
- 会话和工具调用统计；
- 知识库版本管理；
- 管理后台；
- 用户权限和数据隔离；
- Prompt 版本管理；
- API Key 和隐私数据安全；
- Docker 化和线上部署。

---

## 十四、学习本项目的推荐顺序

不要按照文件夹顺序死记代码，建议按照“一次用户请求如何完成”来学习：

1. 先看 `app.py`，理解问题从哪里进入；
2. 看 `agent/react_agent.py`，理解 Agent 如何组装；
3. 看 `agent/tools/agent_tools.py`，理解 Agent 能做什么；
4. 看 `agent/tools/middleware.py`，理解流程如何被监控和切换；
5. 看 `rag/rag_service.py`，理解如何从问题生成专业回答；
6. 看 `rag/vector_store.py`，理解知识从文件到向量库的过程；
7. 看 `model/factory.py`，理解模型对象从哪里产生；
8. 最后看 `config/`、`prompts/` 和 `utils/`，理解整个项目如何联动。

学习时每看到一个函数，都可以问自己四个产品问题：

1. 它解决了哪个用户或业务问题？
2. 它的输入来自哪里？
3. 它的输出会交给谁？
4. 它失败时，用户会看到什么？

当你能回答这四个问题时，就不再只是“跟着视频敲代码”，而是在真正理解和设计一个 Agent 产品。

---

## License

本项目当前用于个人学习与 Agent 开发实践。如需公开发布，请根据实际使用的数据、模型服务和课程资料补充合适的开源协议与版权说明。
