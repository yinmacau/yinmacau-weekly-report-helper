# yinmacau-weekly-report-helper

当前内容是周报小助手单页（页面内版本标记 `2026-11-18-dual-mode`）。样式和脚本都在 `index.html` 里，下载后即可在浏览器打开，不需要安装依赖，也不需要构建。

## 本地打开

1. 下载本仓库，或只下载 `index.html`。
2. 用浏览器直接打开该文件即可。
3. 要正式调用模型时，建议在该文件所在目录启动静态服务后再打开，例如 `python3 -m http.server 8080`，然后访问 `http://127.0.0.1:8080/`。直接用 `file://` 打开可以编辑草稿和使用模拟模式；浏览器常会拦截从 `file://` 发出的跨域模型请求。

## 浏览器

使用较新的桌面浏览器：Chrome / Edge 105 及以上、Safari 15.4 及以上，或 Firefox 121 及以上。页面依赖 `localStorage`、`fetch` 流式读取和 CSS `:has()`。窄屏会把操作条放到页面底部。

## 润色程度

三档都以用户原文为基础扩写，但不按草稿顺序逐项复述。先选出本周 1 条主线和 2—3 个关键事项，优先呈现实质进展、关键卡点、需要协调或决策的事项，以及计划外的明显投入；次要事项合并简写。

- **低**：轻度扩写，理顺原文，写清关键事项的动作和当前状态；不虚构，也不作表达性推断。
- **中**：重点扩写 2—3 个关键事项的过程、推进和卡点；不虚构，也不作表达性推断。
- **高**：补充少量与本周具体卡点、判断或下一步直接相关的理解和意义，可用约 10%–20% 的篇幅作措辞、衔接、价值归纳与合理比喻等表达性推断。比例只是软性参考，不强制写心得；不得新增数字、日期、人名、任务、协作、成果、承诺或未发生的经历等客观事实。

投入过程必须服务于工作推进，不另设“苦劳”章节，不为每个事项机械生成“动作＋理解＋意义”。生成结果可以直接编辑；按意见改写时，以用户手工修改后的版本为底稿。

## 需要自行配置的 API

本页面没有自带服务器，也不会代替你调用模型。

- 「开始润色」和按意见改写会把草稿与密钥直接发到你填写的地址。使用前请自行选择服务商，并填写 Base URL、模型 ID 和你自己的 API Key。
- API Key、两种模式的草稿、姓名、周期、润色程度、当前模式、模型配置及成功生成的历史记录会保存在当前浏览器的 localStorage。换浏览器或换设备不会自动带走这些数据。
- 如果浏览器无法写入 localStorage，数据只在当前会话的内存中保留，页面会提示刷新或关闭后可能丢失。
- 离开公用电脑前，请在「模型与密钥」区域点击「清除全部本地数据」，确认后删除上述数据。只需要删除当前服务商的密钥时，可点「清除密钥」。不要把密钥写进这个文件。
- 地址加上 `?mock` 只进入本地模拟，不发网络请求，也不需要密钥。这不是正式润色。
- 历史记录导入、导出的是本地 JSON，不含 API Key。
- 个别服务商不开放浏览器跨域。请求失败时看页面里的跨域说明，并改用允许浏览器直连的兼容地址。

## 技术实现与数据流

以下以当前 `index.html` 的实际代码为准。`SPEC.md` 和 `docs/weekly-report-dual-mode-delta.md` 包含部分历史需求口径；如果文档与代码不一致，以代码为最终实现。

### 1. 整体技术架构

这是一个纯前端、单文件、无后端、无构建步骤的应用：

- HTML：页面结构。
- CSS：双栏布局、移动端布局、卡片和编辑器样式。
- JavaScript：状态管理、提示词组装、模型请求、SSE 解析、Markdown 渲染、历史记录和本地存储。
- 模型服务：用户自行配置的 OpenAI 兼容接口。
- 数据存储：浏览器 `localStorage`，写入失败时降级为内存。
- 模拟模式：用本地 `mockFetch` 代替网络请求。

核心代码位于 `index.html` 的脚本区域，通过一个 IIFE 封装，避免内部变量污染全局作用域，只通过 `window.WR` 暴露测试接口。

整体数据流如下：

```text
用户输入草稿、姓名、周期、润色程度
                ↓
        DOM input/change 事件
                ↓
     state + localStorage 保存输入
                ↓
       点击“开始润色”/“再改一版”
                ↓
       buildMessages/buildReviseMessages
                ↓
       system prompt + user prompt
                ↓
          requestCompletion
                ↓
   OpenAI 兼容 /chat/completions 请求
                ↓
      SSE 流式解析或 JSON 非流式解析
                ↓
       onDelta 增量追加 state.output
                ↓
       scheduleRender → renderOutput
                ↓
  纯文本编辑区 / Markdown 排版预览区
                ↓
       成功后 addHistory 保存历史
                ↓
     复制、下载、手工编辑、再次改写
```

### 2. 页面启动与初始化

入口是 `init()`，启动顺序如下：

```text
init
 ├─ populateProviders
 ├─ loadProvider
 ├─ setForm
 ├─ readDraftStore
 ├─ loadPersistedMode
 ├─ applySlotToUi
 ├─ renderHistory
 ├─ renderOutput
 ├─ setStatus
 ├─ bind
 └─ syncStickyBarPad
```

#### 初始化服务商

`populateProviders()` 遍历 `PROVIDERS`，创建服务商下拉选项。随后通过 `loadProvider(store.get(KEYS.provider) || 'deepseek')` 恢复当前服务商对应的 Base URL、模型 ID、API Key、模型候选列表、服务商说明和输入框 placeholder。

#### 恢复表单

`setForm(store.getJSON(KEYS.form, {}))` 恢复姓名、周期和润色程度。表单读写分别由 `getForm()`、`setForm()` 和 `saveForm()` 负责。

#### 恢复双模式草稿

`readDraftStore()` 读取以下结构：

```js
{
  regular: '已转正模式草稿',
  newcomer: '新人模式草稿'
}
```

它同时兼容旧版本直接保存字符串的格式：新格式 JSON 分别恢复两种模式；旧格式字符串归入 `regular`，随后迁移成新格式。

#### 恢复当前模式

`loadPersistedMode()` 从 `wr.mode` 读取上次模式。合法值会被恢复，缺失或非法值回退到 `regular`。随后 `applySlotToUi(startMode)` 将该模式的草稿、结果、修改意见等恢复到界面。

#### 绑定事件

最后调用 `bind()`，集中绑定所有按钮、输入框和快捷键事件。

### 3. 核心状态组织

核心状态定义在 `state` 中：

```js
var state = {
  provider: 'deepseek',
  output: '',
  outputSaved: true,
  complete: false,
  plainDirty: false,
  resultMode: 'edit',
  busy: false,
  controller: null,
  lastRun: null,
  lastMessages: null,
  runKind: 'polish',
  uiMode: 'regular',
  runMode: null,
  slots: {
    regular: emptyModeSlot(),
    newcomer: emptyModeSlot()
  }
};
```

这些字段分为五组：

- 当前结果：`output`、`complete`、`resultMode`、`plainDirty`、`outputSaved`。
- 请求状态：`busy`、`controller`。
- 当前模式：`uiMode` 是界面当前模式，`runMode` 是本次请求启动时的模式。
- 请求元数据：`lastRun`、`lastMessages`、`runKind`。
- 双模式数据槽：`slots.regular` 和 `slots.newcomer`。

`emptyModeSlot()` 定义一个模式的完整工作区：

```js
{
  draft: '',
  output: '',
  feedback: '',
  plainDirty: false,
  resultMode: 'edit',
  complete: false,
  outputSaved: true,
  lastRun: null,
  lastMessages: null,
  runKind: 'polish'
}
```

两种模式相互隔离的是草稿、当前结果、修改意见、结果编辑状态、纯文本/预览状态、是否已保存到历史和最近一次运行信息。姓名、周期、润色程度、服务商、Base URL、模型和 API Key 跨模式共享。

### 4. 本地存储实现

存储由 `store` 统一封装。

#### 存储键

```text
wr.provider
wr.baseUrl.{provider}
wr.model.{provider}
wr.apiKey.{provider}
wr.form
wr.draft
wr.history
wr.mode
```

例如 `wr.apiKey.deepseek`、`wr.apiKey.openai`、`wr.model.kimi`。不同服务商的密钥和模型配置彼此独立，切换服务商时不会混用。

#### 基础操作

- `store.get(k)`：优先读取内存 `memStore`，否则读取 `localStorage`；浏览器禁止访问时返回 `null`。
- `store.set(k, v)`：优先写入 `localStorage`；失败后保存到 `memStore`，并通过 `warnStorageFallback()` 提示刷新后可能丢失。
- `store.remove(k)`：同时删除 `localStorage` 和 `memStore` 中的值。
- `store.getJSON(k, fallback)`：负责 JSON 解析；键不存在或 JSON 损坏时返回默认值。

#### 持久化边界

| 数据 | 保存位置 |
| --- | --- |
| API Key、模型、Base URL | `localStorage` |
| 姓名、周期、润色程度 | `wr.form` |
| 两种模式草稿 | `wr.draft` |
| 当前模式 | `wr.mode` |
| 成功生成的结果 | `wr.history` |
| 尚未成功生成的当前结果 | 仅内存 |
| 修改意见 | 仅内存 |
| 手工编辑但尚未进入新历史的结果 | 仅内存 |

因此刷新页面后，草稿会恢复；当前结果主要通过历史记录恢复；未保存到历史的手工修改可能丢失。

### 5. 服务商、模型和密钥功能

#### 切换服务商

调用链为：

```text
provider change
  → loadProvider(selectedId)
  → hideError()
  → markModelDirty()
```

`loadProvider()` 从对应存储键读取该服务商的配置；没有保存过则使用 `PROVIDERS` 中的预设。

#### 输入即保存

- Base URL：`input → saveBaseUrl`。
- 模型：`input → saveModel`。
- API Key：`input → saveKey`。

如果 Base URL 或模型等于服务商默认值，保存函数会删除自定义存储项，下次直接使用预设。API Key 按当前服务商保存到 `KEYS.apiKey(state.provider)`。

#### 显示和隐藏密钥

`toggle-key` 通过切换 input 的 `type` 实现 `password ↔ text`。输入框失焦时强制恢复为 `password`。

#### 折叠面板自动收起

`markModelDirty()` 标记配置已修改并更新摘要。当焦点离开整个模型面板时，`maybeCollapseModelPanel()` 检查焦点位置、是否有修改和配置是否完整，满足条件才自动收起。

#### 清除密钥和全部数据

- “清除密钥”只删除当前服务商的 API Key。
- “清除全部本地数据”在确认后删除所有服务商配置、草稿、历史和表单，并重置双模式状态，由 `clearAllLocalData()` 实现。

### 6. 双模式实现

#### 模式选择配置

`promptBundle(mode)` 是模式与提示词之间的路由：

```text
regular
 ├─ SYSTEM_PROMPT
 ├─ USER_TEMPLATE
 ├─ REVISE_TEMPLATE
 ├─ SAMPLE_DRAFT
 └─ 读者：直属领导

newcomer
 ├─ SYSTEM_PROMPT_NEWCOMER
 ├─ USER_TEMPLATE_NEWCOMER
 ├─ REVISE_TEMPLATE_NEWCOMER
 ├─ NEWCOMER_FRAME
 └─ 读者：导师
```

后续生成函数统一通过 `promptBundle()` 取当前模式资源，不需要在各处重复判断模式。

#### 切换模式

```text
用户点击模式 radio
        ↓
setUiMode(next)
        ↓
是否正在生成？
  ├─ 是：toast，拒绝切换
  └─ 否：
       stashCurrentMode()
            ↓
       保存当前模式的草稿、结果、反馈等到 slot
            ↓
       applySlotToUi(next)
            ↓
       恢复目标模式的 slot 到 state 和 DOM
            ↓
       persistMode(next)
            ↓
       renderHistory()
```

关键函数职责如下：

- `stashCurrentMode()`：当前界面 → 当前模式 slot。
- `applySlotToUi()`：目标模式 slot → 当前界面。
- `applyModeChrome()`：更新按钮文案、placeholder 等模式相关外观。
- `persistMode()`：保存当前模式。

#### 示例草稿与填写框架

点击按钮时先通过 `promptBundle(currentUiMode())` 获取当前模式资源，再插入已转正的 `SAMPLE_DRAFT` 或新人的 `NEWCOMER_FRAME`。如果草稿已有内容且不等于待插入内容，会先确认是否覆盖。

### 7. 提示词生成

#### 系统提示词

`fillSystemPrompt(opts)` 先通过 `promptBundle()` 选择系统提示词，然后替换：

```text
{{ROLE}}      → 未填写
{{INTENSITY}} → 低 / 中 / 高
{{AUDIENCE}}  → 直属领导 / 导师
{{LANG}}      → 跟随草稿
```

低、中、高规则不是 JavaScript 对文本进行算法扩写，而是写进系统提示词，由模型执行：

- 低：整理动作和当前状态，不虚构、不作表达性推断。
- 中：重点展开 2—3 个关键事项的过程、推进和卡点。
- 高：允许约 10%–20% 与具体卡点、判断或下一步相关的表达性推断，但不能新增客观事实。

#### 首次润色消息

`buildUserMessage(opts, draft)` 把姓名、周期和原始草稿插入用户模板。`buildMessages()` 最终生成：

```js
[
  { role: 'system', content: fillSystemPrompt(opts) },
  { role: 'user', content: buildUserMessage(opts, draft) }
]
```

这里不是多轮对话请求；每次都重新发送完整的 system 和 user 消息。

#### 按意见改写消息

`buildReviseMessage()` 将当前结果、修改意见和原始草稿放进同一个 user 消息，随后 `buildReviseMessages()` 再拼上当前模式的系统提示词：

```text
原始草稿 ─────────────────────┐
                              ├─→ 改写 user message
当前结果（含用户手工修改） ───┤
                              │
修改意见 ─────────────────────┘
```

再次改写以当前结果为底稿，原始草稿用于核对事实，而不是简单地从原始草稿重新生成。

### 8. “开始润色”的完整实现路径

入口是 `startPolish()`：

```text
点击“开始润色”或 Ctrl/⌘ + Enter
                ↓
           startPolish
                ↓
      syncOutputFromEditor
                ↓
  当前结果有未保存的手工修改？
       ├─ 是：确认是否覆盖
       └─ 否：继续
                ↓
      getForm + 当前草稿 + 当前模式
                ↓
          buildMessages
                ↓
   startGeneration('polish', messages)
```

`startGeneration()` 的步骤如下。

#### 防止并发请求

`if (state.busy) return` 保证同一时间只允许一个生成任务。

#### 校验

`validate()` 检查草稿、Base URL、模型名和 API Key。非模拟模式下，Base URL 必须是合法 HTTP/HTTPS 地址。如果缺失配置位于模型面板中，会自动展开面板并聚焦对应输入框。

#### 保存旧结果快照

`captureOutputSnapshot()` 保存旧结果、保存状态、完成状态、编辑/预览模式、`plainDirty`、上次运行信息和结果元信息，用于请求失败、空响应或未产生内容的中止时恢复旧结果。

#### 冻结本次请求上下文

函数读取并保存当前表单、草稿、服务商、模型和 `runMode`。这些值用于本次请求和成功后的历史记录，避免依赖请求结束时的界面状态。

#### 清空结果区并重置状态

```js
state.output = '';
state.outputSaved = true;
state.complete = false;
state.resultMode = 'edit';
state.plainDirty = false;
```

结果元信息同时显示服务商、模型和润色程度。

#### 创建中止控制器

```js
var controller = new AbortController();
state.controller = controller;
setBusy(true);
```

`setBusy(true)` 会隐藏“开始润色”、显示“停止”、禁止修改反馈、将结果编辑框设为只读并禁止服务商切换。

#### 调用请求层

```js
requestCompletion({
  url,
  apiKey,
  model,
  messages,
  signal: controller.signal,
  fetchImpl: MOCK_MODE ? mockFetch : null,
  onState: setStatus,
  onDelta: onDelta,
  onNotice: showNotice
});
```

每收到一段文本，依次执行：

```js
state.output += t;
state.outputSaved = !state.output;
scheduleRender();
```

即追加到权威结果字符串、标记部分结果尚未进入历史，并请求下一动画帧更新界面。

#### 成功处理

如果返回正文为空，则显示“模型没有返回内容”、尝试恢复旧结果且不保存历史。如果有正文，则设置完成状态、恢复可编辑状态、渲染 Markdown、调用 `addHistory()`，最后设置 `outputSaved = true`。

#### 统一收尾

无论成功或失败，最终都会清除 `state.controller`、调用 `setBusy(false)`、`stashCurrentMode()` 和 `renderOutput()`，将当前结果同步进当前模式的内存 slot。

### 9. 模型请求层

请求层是 `requestCompletion(cfg)`。

#### URL 组装

`buildUrl()` 去除空格和末尾斜杠；如果用户已经填了 `/chat/completions`，先去掉，再统一追加 `/chat/completions`。例如：

```text
https://api.openai.com/v1
→ https://api.openai.com/v1/chat/completions
```

#### 请求体

`buildRequestBody()` 生成：

```js
{
  model: model,
  messages: messages,
  stream: true,
  temperature: 0.3
}
```

#### 请求头与浏览器策略

```js
{
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: 'Bearer ' + apiKey
  },
  credentials: 'omit',
  referrerPolicy: 'no-referrer',
  cache: 'no-store',
  signal
}
```

请求不携带目标站点的 Cookie、不发送 referrer、不缓存，并可通过 `AbortController` 中止。

#### 流式优先，非流式降级

默认先发送 `stream: true`，有两条降级路径：

1. 服务商返回 400、422 或 501，且错误正文包含 `stream`：提示后重新发送 `stream: false`，按 JSON 读取。
2. 请求流式但服务商直接返回 JSON，或浏览器不支持流式读取：直接走 `readJson()`。

`readJson()` 读取完整响应、解析 JSON、检查 `error`、提取 `choices[0].message.content`，最后一次性调用 `onDelta(content)`。因此上层不需要区分逐段追加和一次追加。

### 10. SSE 流式解析

解析链路如下：

```text
浏览器字节流
   ↓ TextDecoder
文本分片
   ↓ createSSEParser
完整 SSE 事件
   ↓ interpretSSEData
正文增量 / 完成标记 / 错误
   ↓ onDelta
state.output
```

#### 跨字节分片解码

`readStream()` 使用 `TextDecoder('utf-8')` 和 `decoder.decode(chunk.value, { stream: true })`。`stream: true` 会保留不完整字节，避免一个中文字符被拆到两个网络分片时出现乱码。

#### 跨文本分片组行

`createSSEParser()` 内部维护：

- `pending`：上次未接收完整的一行。
- `dataLines`：当前事件的多行 `data`。
- `eventName`：事件名。

每次 `feed(chunk)` 将新分片接到 `pending` 后，按 `\r\n`、`\r`、`\n` 拆行；最后半行留回 `pending`，完整行交给 `processLine()`，空行触发 `dispatch()`。它还处理 `: keep-alive` 注释、多行 `data:`、末尾单独的 `\r`，以及流结束时没有空行的事件。

#### 从事件中提取正文

`interpretSSEData()` 处理以下情况：

- `[DONE]`：返回 `done: true`。
- 空数据：忽略。
- JSON 中的 `error`：返回错误。
- `choices[0].delta.content`：返回正文增量。
- 非流式风格的 `choices[0].message.content`：兼容读取。
- `reasoning_content`：不显示。
- 多行且每行是独立 JSON 的网关格式：递归解析。

#### 读取循环

`pump()` 递归调用 `reader.read()`：有分片时解码并喂给 SSE 解析器；收到 `[DONE]` 时取消后续读取；流结束时 flush 解码器和解析器并返回完整正文；流中出错时取消 reader 并抛出错误。普通读取异常会包装成 `StreamError`，附带已接收的部分正文。

### 11. 结果区渲染

结果区的权威数据始终是 `state.output`，界面有三种呈现：空状态、可编辑纯文本和 Markdown 排版预览。核心函数是 `renderOutput()`。

#### 流式渲染节流

每个 SSE 片段不直接操作 DOM，而是通过以下链路更新：

```text
onDelta
  → scheduleRender
      → requestAnimationFrame
          → renderOutput
```

同一动画帧内收到多个片段只渲染一次，避免高频 DOM 更新。

#### 自动滚动

渲染前计算用户是否接近底部。只有正在生成且用户原本接近底部时才自动滚到底部；用户向上查看前文时不会被强制拉回底部。

#### 编辑态与预览态

`setResultMode(mode)` 设置 `edit` 或 `preview`：编辑态显示 `textarea#result-source`，预览态显示 `article#result-md`。生成过程中使用编辑态，以纯文本方式展示流式内容。

### 12. Markdown 渲染和纯文本转换

项目没有引入第三方 Markdown 库，而是自己实现小型解析器。

#### Markdown → HTML

入口为 `renderMarkdown(src) → renderBlocks(lines)`，支持标题、段落、有序/无序列表、嵌套列表、引用、代码围栏、表格、分隔线、粗体、斜体、删除线、行内代码、链接和 `【待补充】` 高亮。

主要函数职责：

- `renderBlocks()`：块级解析。
- `renderList()`：列表与嵌套列表。
- `renderInline()`：行内格式。
- `splitTableRow()`：表格单元格。
- `dedent()`：嵌套块缩进处理。

#### XSS 防护

`renderInline()` 先提取代码段和链接并转成受控占位符，再对其他文本调用 `escapeHtml()`，随后生成有限的白名单格式标签，最后恢复已经转义的代码和链接 HTML。链接协议只接受 `http:`、`https:` 和 `mailto:`，`javascript:` 等协议不会生成可点击链接。

#### Markdown → 纯文本

`mdToPlain()` 用于默认结果编辑框和“复制纯文本”。它会去掉标题和强调标记、保留代码正文和列表符号、将表格转换为“表头：值”的分行文本、将链接转换成可读文本，并处理未闭合的部分 Markdown 标记。它不会修改原始 `state.output`，只返回转换后的字符串。

### 13. 用户手工编辑结果

通过 `plainDirty` 区分两种状态。

#### 用户没有编辑过

```text
state.output = 模型返回的 Markdown
编辑框内容 = mdToPlain(state.output)
plainDirty = false
```

此时复制 Markdown 会得到原始 Markdown，复制纯文本会得到转换后的文本，排版预览按 Markdown 渲染。

#### 用户编辑过纯文本

编辑框的 `input` 事件比较当前值与 `displayPlain(state.output)`。如果不同，则执行：

```js
state.plainDirty = true;
state.output = el.resultSource.value;
state.outputSaved = false;
```

此后用户编辑框里的文本成为新的权威版本，不再尝试把它反推成 Markdown 语法。后续“按意见再改一版”、下载和复制都使用用户修改后的文本，该结果会被视为“尚未保存到历史”。

`syncOutputFromEditor()` 用于在复制、切换预览、切换模式等操作前，再同步一次编辑框内容。

### 14. “按意见再改一版”的实现路径

入口是 `startRevise()`：

```text
点击“按意见再改一版”
          ↓
检查修改意见非空
          ↓
getCurrentOutput
          ↓
同步用户手工编辑后的当前结果
          ↓
检查当前结果非空
          ↓
buildReviseMessages(
  当前表单,
  原始草稿,
  当前结果,
  修改意见,
  当前模式
)
          ↓
startGeneration('revise', messages)
```

之后完全复用首次润色的校验、请求、流式输出、停止、错误处理、结果渲染和历史保存，区别只在消息内容和 `runKind`。

新生成的历史记录保存原始草稿、新结果、模式、姓名、周期、档位、服务商和模型；修改意见本身不单独进入历史记录。

### 15. 停止、失败与旧结果恢复

#### 停止生成

`stopPolish()` 调用 `state.controller.abort()`，使请求或流式读取抛出 `AbortError`，随后进入 `startGeneration()` 的错误处理分支。

#### 没有收到任何新内容

如果旧结果存在且本次没有产生新正文，`restoreOutputSnapshot(previousOutput)` 会恢复生成前的结果，并针对停止、失败或空响应显示相应提示。

#### 已经收到部分结果

如果已经有新正文，则不恢复旧结果：部分结果保留在结果区，可以复制，但 `complete` 不会设为成功，也不会自动写入历史，避免把不完整周报当成成功结果保存。

#### 错误分类

`classifyError()` 将错误转换为中文提示，包括网络断开或 CORS、401 密钥问题、402 余额不足、403 无权限、404 模型或地址错误、429 请求频繁、5xx 服务商异常、400 请求参数错误、空正文、流中断和流内 API 错误。原始错误显示前会调用 `redactKey()`，把当前 API Key 替换成掩码。

### 16. 历史记录数据流

#### 成功生成后新增历史

```text
startGeneration 成功
        ↓
addHistory(entry)
        ↓
sanitizeHistoryEntry
        ↓
loadHistory
        ↓
新记录放到数组最前面
        ↓
saveHistory
        ↓
renderHistory
```

每条历史主要包含：

```js
{
  id,
  createdAt,
  provider,
  model,
  intensity,
  name,
  period,
  draft,
  output,
  mode
}
```

历史不包含 API Key、Base URL、完整请求消息或修改意见。

#### 数量和容量限制

```js
HISTORY_LIMIT = 20;
HISTORY_MAX_CHARS = 1500000;
```

`saveHistory()` 最多保留 20 条；JSON 超过约 150 万字符时从末尾删除旧记录，至少保留一条。写入失败时由 `store` 自动进入内存降级。

#### 历史数据清洗

`sanitizeHistoryEntry()` 检查对象结构、ID、创建时间和文本字段类型，并规范化润色程度。对象、数组、布尔值等非法文本字段会导致整条记录被拒绝。

#### 历史模式兼容

`entryModeInfo()` 和 `classifyModeValue()` 区分：

- 没有 `mode` 字段：旧记录，按已转正处理。
- `mode: "regular"`：已转正。
- `mode: "newcomer"`：新人。
- 显式未知值：不静默归入已转正，而是拒绝载入或导入。

历史列表显示全部模式，不按当前模式过滤，但每条会显示模式标签。

#### 载入历史

```text
检查是否正在生成
      ↓
找到目标历史
      ↓
识别目标模式
      ↓
目标结果是否有未保存修改？
  ├─ 是：确认覆盖
  └─ 否：继续
      ↓
构造新的 emptyModeSlot
      ↓
恢复草稿和结果
      ↓
切换到历史所属模式
      ↓
applySlotToUi
      ↓
恢复姓名、周期、润色程度
      ↓
保存草稿和表单
      ↓
renderOutput + renderHistory
```

#### 删除和清空

单条删除按 `id` 过滤后重新保存；清空全部在确认后移除 `wr.history`。

#### 导出

`exportHistory()` 读取并清洗历史，检查是否含 `apiKey`、`authorization`、`bearer` 等敏感字段名，然后创建 JSON Blob，通过临时 `<a download>` 下载。

#### 导入

`importHistoryFile(file)` 使用 `FileReader` 读取 JSON，支持顶层数组、`{ items: [...] }` 和 `{ records: [...] }`。导入时跳过含敏感字段、显式未知模式、非法或重复 ID 的记录，再与现有记录合并，按 `createdAt` 倒序排列，最后执行数量与容量限制。

### 17. 复制和下载

#### 复制

`copyText()` 优先使用 `navigator.clipboard.writeText(text)`。失败或不存在时，创建隐藏 textarea、写入并选中文本、执行 `document.execCommand('copy')`，最后删除 textarea。

两个按钮的数据来源不同：

```text
复制 Markdown → getCurrentOutput()
复制纯文本   → getDisplayPlain()
```

#### 下载 Markdown

`downloadMarkdown()` 读取当前结果，创建 `text/markdown` Blob 和临时对象 URL，通过临时 `<a download>` 触发下载，最后延迟释放对象 URL。

文件名由 `makeFilename()` 生成：

```text
周报-{姓名或未命名}-{周期或本地日期}.md
```

生成时会清除 Windows 文件名非法字符、控制字符和过长内容。

### 18. 模拟模式实现

通过以下 URL 参数启用：

```text
?mock
?mock=slow
?mock=401
?mock=402
?mock=404
?mock=429
?mock=500
?mock=network
?mock=blank
?mock=xss
```

`getMockScenario()` 同时检查 query 和 hash。启用后，请求使用 `fetchImpl: mockFetch`、`mock://local/chat/completions` 和模拟密钥，因此不会发出真实网络请求。

`mockFetch()` 会模拟 HTTP 或网络错误，根据 system prompt 判断新人/已转正模式和润色程度，构造本地 Markdown 结果，再包装成 OpenAI 风格 SSE 事件。它使用 `TextEncoder` 转成字节，按随机字节长度切片，故意制造跨中文、跨 SSE 行分片，最后通过 `ReadableStream` 异步返回。

所以模拟模式会实际经过 `requestCompletion → readStream → TextDecoder → createSSEParser → interpretSSEData → state.output → renderOutput`，但不能验证真实模型的润色质量。

### 19. 响应式布局

#### 桌面端

宽度 `≥768px` 时，`.app-workspace` 使用两列 Grid：

```css
grid-template-areas:
  "dhead rhead"
  "dedit redit";
```

即草稿标题区与结果标题区并排，草稿编辑区与结果编辑区并排。两个编辑区高度一致，并分别内部滚动。

#### 手机端

宽度 `<768px` 时变成单栏，顺序为草稿标题、草稿编辑框、结果标题、结果编辑框。主操作按钮固定在屏幕底部。

#### 底部遮挡处理

`syncStickyBarPad()` 测量底部操作条真实高度并写入 CSS 变量 `--sticky-bar-h`。主区域据此增加底部 padding，toast 也据此调整位置。该函数会在初始化、状态变化、`busy` 变化、窗口 resize 和 `visualViewport` resize 时重新计算。

### 20. 关键函数交互关系

```text
init
 ├─ populateProviders
 ├─ loadProvider
 │   └─ store.get / updateModelSummary
 ├─ setForm
 ├─ readDraftStore
 ├─ applySlotToUi
 │   ├─ applyModeChrome
 │   └─ renderOutput
 ├─ renderHistory
 └─ bind

startPolish
 ├─ syncOutputFromEditor
 ├─ getForm
 ├─ buildMessages
 │   ├─ fillSystemPrompt
 │   │   └─ promptBundle
 │   └─ buildUserMessage
 └─ startGeneration
     ├─ validate
     ├─ captureOutputSnapshot
     ├─ buildUrl
     ├─ setBusy
     └─ requestCompletion
         ├─ buildRequestBody
         ├─ fetch/mockFetch
         ├─ readStream
         │   ├─ createSSEParser
         │   └─ interpretSSEData
         └─ readJson
             ↓
         onDelta
             ├─ state.output +=
             └─ scheduleRender
                 └─ renderOutput
                     ├─ mdToPlain
                     └─ renderMarkdown
             ↓
         成功 → addHistory → saveHistory → renderHistory
         失败 → classifyError → showError
         收尾 → stashCurrentMode → renderOutput

startRevise
 ├─ getCurrentOutput
 ├─ buildReviseMessages
 │   ├─ fillSystemPrompt
 │   └─ buildReviseMessage
 └─ startGeneration
     └─ 复用上述完整链路

setUiMode
 ├─ stashCurrentMode
 ├─ applySlotToUi
 ├─ persistMode
 └─ renderHistory

restoreHistory
 ├─ loadHistory
 ├─ entryModeInfo
 ├─ setUiMode
 ├─ applySlotToUi
 ├─ setForm
 ├─ saveDraft
 └─ renderOutput
```

### 21. 当前实现的边界

1. 低中高档由提示词约束，不是代码对正文做确定性扩写。JavaScript 负责传参和展示，实际选材、重组、扩写由模型完成。
2. 没有事实一致性校验器。“不新增数字、人物、任务”等要求依靠提示词和模型遵守，代码不会逐句比对事实。
3. 没有应用自有后端。浏览器直接连接用户填写的模型地址，因此能否调用受 CORS 限制。
4. 手工修改不会自动回写旧历史，只会把 `outputSaved` 设为 `false`；再次成功生成后，新版本作为新历史保存。
5. 当前结果和修改意见主要保存在内存。持久化的是草稿和成功历史，不是完整工作区快照。
6. 中止和流中断的部分结果不会自动进入历史。只有完整、非空且成功结束的响应才自动保存。
7. 没有统一请求超时。停止主要依赖用户点击“停止”，由 `AbortController` 完成。

这套实现的核心设计是：DOM 负责输入，`state` 负责当前工作区，`slots` 负责双模式隔离，消息构造函数负责提示词，`requestCompletion` 负责协议适配，`state.output` 作为结果唯一数据源，渲染和历史都围绕它展开。
