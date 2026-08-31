# AnythingLLM 智能对话助手

## 1. 应用简介
AnythingLLM 是一款全栈式、多用户、私有化的企业级 AI 知识库（RAG）解决方案。它能够将您的本地文档（PDF、TXT、Docx 等）或在线资源转化为 AI 可理解的知识，并支持通过 API 接入各种大语言模型。


## 2. YAML 参数详解

### 核心服务配置
- `image: cloud-harbor.com:8080/app/anythingllm:v0.1.0`: 指定容器镜像及其版本标签。
- `container_name: anythingllm`: 定义容器在 Docker 中的唯一名称。
- `ports: ["3007:3001"]`: 端口映射，将容器内部服务端口 3001 映射到宿主机的 3007 端口。
- `cap_add: [SYS_ADMIN]`: 增加系统管理员权限，用于支持容器内某些沙箱环境解析复杂文档。
- `restart: always`: 容器退出策略，确保在崩溃或系统重启后自动恢复服务。

### 环境变量 (LLM 推理,可使用本地模型)
- `LLM_PROVIDER: openai`: 设置模型供应协议。通义千问提供 OpenAI 兼容接口，故设为 `openai`。
- `OPENAI_BASE_PATH`: 阿里云通义千问 API 的兼容模式请求地址。
- `OPENAI_API_KEY`: 您的阿里云 DashScope 认证密钥。
- `OPENAI_MODEL_PREF: qwen-plus`: 指定使用的通义千问模型版本（如 `qwen-plus`、`qwen-max` 等）。
- `OPENAI_MODEL_TOKEN_LIMIT: 4096`: 限制单次对话的最大上下文长度（Token 数）。

### 环境变量 (Embedding 向量化)
- `EMBEDDING_ENGINE: openai`: 指定向量模型引擎。
- `EMBEDDING_BASE_PATH`: 向量模型 API 的请求路径。
- `EMBEDDING_MODEL_PREF: text-embedding-v3`: 使用通义千问专用的 v3 向量模型。

### 系统与存储
- `JWT_SECRET`: 用于系统用户登录态签名的加盐密钥。
- `STORAGE_DIR: /app/server/storage`: 容器内部定义的数据存储根目录。
- `VECTOR_DB: lancedb`: 使用内置的轻量级向量数据库 LanceDB。
- `WHISPER_PROVIDER/TTS_PROVIDER`: 语音识别与合成服务的提供商，此处均设置为本地原生处理。
- `volumes (device: /home/ava/anythingllm/anythingllm_data)`: 数据持久化路径。将宿主机的实际物理路径映射给容器，确保即便容器销毁，用户的文档和配置也不会丢失。