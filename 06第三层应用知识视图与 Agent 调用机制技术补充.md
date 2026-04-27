# 第三层应用知识视图与 Agent 调用机制技术补充

## 1. 文档目的

本文作为项目方案中「技术设计」部分的补充说明，重点解释：

- 为什么第三层应用知识视图更适合 Agent 调用；
- Agent 如何调用第三层视图；
- 第三层视图如何从“知识展示”升级为“任务执行支撑”；
- 以“登录问题排查场景”为例，说明从知识组装到 Agent 执行的完整链路。

---

## 2. 背景：第三层应用知识视图是什么

在企业 AI 知识库中，可以将知识处理过程理解为三层：

```text
第一层：原始知识资产层
第二层：知识单元加工层
第三层：应用知识视图层
```

其中，第三层的核心目标是：

> 将第二层知识单元按照真实业务消费方式，组装成可直接被人、Workflow、Agent、接口使用的场景化知识资产。

第三层不是简单展示文档，而是把分散的知识单元重新组织成：

- 文档问答知识库
- FAQ 标准问答库
- 规则片段库
- SOP 流程库
- 实体综合档案
- 项目知识包
- 场景化知识视图
- 证据包视图
- Agent 专用知识包
- Workflow 调用视图
- 知识服务 API

对于 Agent 来说，第三层的价值在于：

> Agent 不需要面对一堆散乱文档，而是可以调用一个结构清晰、边界明确、输入输出明确的任务知识包。

---

## 3. 为什么第三层更适合 Agent 调用

### 3.1 Agent 调用的不是文档，而是任务上下文

传统知识库给 Agent 的通常是：

```text
这里有很多文档，你自己去找答案。
```

第三层给 Agent 的是：

```text
你现在要处理某个业务场景，这是本任务需要的规则、流程、案例、模板、证据和下一步动作。
```

两者的差异在于：

| 类型       | Agent 面对的内容     | Agent 需要承担的工作       | 风险 |
| ---------- | -------------------- | -------------------------- | ---- |
| 原始文档   | 完整文档、表格、记录 | 自己解析、检索、判断、组织 | 高   |
| 知识单元   | 原子化知识块         | 自己找、筛、拼、解释       | 中   |
| 第三层视图 | 场景化知识资产       | 按结构调用、执行、输出     | 低   |

简单来说：

```text
第一层：把资料给 Agent
第二层：把知识块给 Agent
第三层：把任务工具包给 Agent
```

Agent 更适合使用第三层，因为第三层已经提前完成了：

- 找什么；
- 怎么筛；
- 怎么拼；
- 按什么顺序使用；
- 用什么模板输出；
- 满足什么条件进入下一步；
- 依据哪些证据给出结论。

---

### 3.2 第三层把知识变成可调用对象

Agent 更适合调用结构化对象，而不是阅读长文档。

例如，一个问题排查视图可以封装成：

```yaml
tool_name: get_troubleshooting_view
description: 根据用户问题，返回对应的问题排查知识视图
input:
  - user_question
  - user_id
  - product_id
  - customer_context
output:
  - matched_view
  - sections
  - recommended_next_action
  - source_refs
```

这样，Agent 调用的不是一篇《登录问题处理文档》，而是一个可执行的「登录问题排查视图」。

---

### 3.3 第三层天然带有任务语义

第二层知识单元可能是分散的：

```text
知识单元 A：登录失败时先检查网络连接
知识单元 B：忘记密码可通过手机号重置
知识单元 C：系统采用 OAuth2.0 认证
知识单元 D：某客户因 DNS 解析异常导致无法登录
知识单元 E：L1 排查无效后需升级到 L2
```

这些知识单元本身有价值，但 Agent 还需要判断：

- 哪些是排查步骤；
- 哪些是操作指引；
- 哪些是背景知识；
- 哪些是相似案例；
- 哪些是升级规则。

第三层会把它们组织成：

```text
登录问题排查手册
├─ 快速排查
├─ 自助操作指引
├─ 原理说明
├─ 相似案例
└─ 升级规则
```

这样 Agent 可以直接按任务结构推进，而不是临时组织上下文。

---

### 3.4 第三层可以减少幻觉

Agent 出错往往不是因为不会生成语言，而是因为：

- 找到了过期文档；
- 把背景知识当成操作规则；
- 把案例当成标准流程；
- 忽略权限边界；
- 没有引用来源；
- 自己补全了不存在的步骤。

第三层可以通过以下机制降低风险：

- 权限过滤；
- 版本过滤；
- 可信度排序；
- source_refs 来源引用；
- 规则优先级；
- 模板约束；
- 升级条件；
- 证据包。

因此，Agent 的输出不再只是“看起来合理”，而是可以追溯到具体知识单元和业务规则。

---

## 4. Agent 如何调用第三层视图

Agent 调用第三层视图，一般可以拆成 8 个步骤：

```text
用户输入问题
→ Agent 识别意图
→ 匹配第三层视图
→ 拉取视图结构
→ 按视图层级选择当前该用哪一段
→ 生成对话式排查步骤
→ 根据用户反馈继续展开下一层
→ 解决 / 升级 / 创建工单
```

对应到问题排查场景：

```text
用户反馈登录失败
→ 识别为“登录问题排查场景”
→ 调用 view_login_issue
→ 默认读取“快速排查”
→ 先问网络、密码、账号状态
→ 如果未解决，再展开“自助操作指引”
→ 如果还未解决，再参考“相似案例”
→ 最后触发“升级到 L2”
```

---

## 5. 第三层视图需要暴露的接口能力

为了让 Agent 稳定调用，第三层视图不应只是一份 YAML 配置，还应抽象为几类接口能力。

### 5.1 视图匹配接口：我该用哪个视图？

用于判断用户问题应该进入哪个第三层视图。

```yaml
tool: match_knowledge_view
input:
  user_question: string
  context:
    product_id: string
    user_role: string
    customer_level: string
output:
  matched_view_id: string
  view_name: string
  confidence: number
  trigger_reason: string
```

示例：

```json
{
  "user_question": "我登不上系统，一直提示密码错误"
}
```

返回：

```json
{
  "matched_view_id": "view_login_issue",
  "view_name": "登录问题排查手册",
  "confidence": 0.94,
  "trigger_reason": "命中关键词：登录、密码错误；语义匹配：登录失败场景"
}
```

---

### 5.2 视图读取接口：这个视图包含哪些层级？

用于获取视图结构。

```yaml
tool: get_knowledge_view
input:
  view_id: string
  mode: summary | full | progressive
output:
  view_schema:
    sections:
      - section_name
      - section_type
      - default_state
      - priority
      - source_refs
```

返回示例：

```json
{
  "view_id": "view_login_issue",
  "sections": [
    {
      "section": "快速排查",
      "type": "checklist",
      "default_state": "expanded",
      "priority": 1
    },
    {
      "section": "自助操作指引",
      "type": "accordion",
      "default_state": "collapsed",
      "priority": 2
    },
    {
      "section": "为什么登录会失败？",
      "type": "collapsible",
      "default_state": "collapsed",
      "priority": 3
    },
    {
      "section": "相似案例",
      "type": "cards",
      "default_state": "collapsed",
      "priority": 4
    },
    {
      "section": "仍未解决？",
      "type": "action",
      "default_state": "collapsed",
      "priority": 5
    }
  ]
}
```

---

### 5.3 分段调用接口：当前阶段需要展开哪一段？

用于支持渐进式披露，避免 Agent 一次性读取完整视图。

```yaml
tool: get_view_section
input:
  view_id: string
  section_name: string
  user_context:
    current_step: string
    previous_attempts: array
output:
  section_content:
    type: checklist | steps | cards | action
    content: object
    source_refs: array
```

这个接口解决的问题是：

> Agent 不需要一次性加载全部知识，只在当前阶段调用需要的内容。

---

### 5.4 动作执行接口：需要创建工单、升级、调用系统吗？

第三层视图不仅可以提供知识，还可以触发后续动作。

```yaml
tool: execute_view_action
input:
  view_id: string
  action_name: string
  action_payload:
    user_id: string
    issue_summary: string
    completed_steps: array
output:
  action_result:
    ticket_id: string
    assignee: string
    sla: string
    next_update_time: string
```

示例：

```json
{
  "view_id": "view_login_issue",
  "action_name": "submit_to_L2",
  "action_payload": {
    "issue_summary": "用户登录失败，重置密码、切换网络后仍未解决",
    "completed_steps": [
      "检查网络",
      "确认账号密码",
      "重置密码",
      "切换网络"
    ]
  }
}
```

返回：

```json
{
  "ticket_id": "T20260424-001",
  "assignee": "L2 技术支持",
  "sla": "30 分钟内响应"
}
```

---

## 6. 示例：登录问题排查视图

### 6.1 第二层知识单元

第二层是原子化、分散存储的知识条目：

```yaml
knowledge_items:
  - item_id: ki_001
    type: 排查步骤
    title: "登录失败排查步骤"
    content: "1. 检查网络连接 2. 验证账号密码 3. 查看账户状态"
    tags: [登录问题, 排查步骤]

  - item_id: ki_002
    type: 操作手册
    title: "如何重置密码"
    content: "点击忘记密码 → 验证手机号 → 设置新密码"
    tags: [登录问题, 操作手册]

  - item_id: ki_003
    type: 背景知识
    title: "登录认证流程原理"
    content: "系统采用 OAuth2.0 认证，流程包括..."
    tags: [登录问题, 原理]

  - item_id: ki_004
    type: 历史案例
    title: "案例：某客户登录异常处理"
    content: "问题：用户反馈无法登录。解决：DNS 解析问题..."
    tags: [登录问题, 案例]

  - item_id: ki_005
    type: 升级规则
    title: "L1 支持升级规则"
    content: "如果排查步骤 1-3 均无法解决，升级到 L2..."
    tags: [升级规则, L1支持]
```

---

### 6.2 第三层组装规则

第三层根据业务场景，将第二层知识单元组装成一个可直接使用的排查视图。

```yaml
problem_troubleshooting_view:
  view_name: "登录问题排查手册"
  applicable_scenario: "用户反馈登录相关问题"

  assembly_rules:
    - trigger_keywords: ["登录", "无法登录", "登录失败", "密码错误"]

    - section: "排查步骤"
      filter: "type='排查步骤' AND tags包含'登录问题'"

    - section: "操作指引"
      filter: "type='操作手册' AND tags包含'登录问题'"

    - section: "原理说明"
      filter: "type='背景知识' AND tags包含'登录问题'"
      display_mode: "渐进式披露"

    - section: "相似案例"
      filter: "type='历史案例' AND tags包含'登录问题'"
      display_mode: "智能推荐"

    - section: "仍未解决？"
      filter: "type='升级规则' AND tags包含'L1支持'"
```

---

### 6.3 第三层组装结果

```yaml
assembled_view:
  view_id: view_login_issue
  view_name: "登录问题排查手册"
  trigger: "用户反馈登录相关问题"

  - section: "快速排查"
    type: checklist
    state: expanded
    content:
      - "检查网络连接是否正常"
      - "确认账号密码输入正确（注意大小写）"
      - "查看账户是否被锁定或过期"
    source_refs: [ki_001]

  - section: "自助操作指引"
    type: accordion
    state: collapsed
    content:
      - title: "忘记密码怎么办？"
        steps: ["点击忘记密码 → 验证手机号 → 设置新密码"]
        source_refs: [ki_002]

  - section: "为什么登录会失败？"
    type: collapsible
    state: collapsed
    content: "系统采用 OAuth2.0 认证，流程包括客户端请求授权..."
    source_refs: [ki_003]

  - section: "相似案例"
    type: cards
    state: collapsed
    content:
      - title: "某客户登录异常处理"
        summary: "DNS 解析问题导致无法连接认证服务器"
        match_score: 0.92
        source_refs: [ki_004]

  - section: "仍未解决？"
    type: action
    state: collapsed
    content:
      action: "提交工单升级至 L2 技术支持"
      condition: "已尝试上述所有步骤仍无法解决"
      sla: "30 分钟内响应"
    source_refs: [ki_005]
```

---

## 7. Agent 调用示例

### 7.1 用户输入

```text
我今天突然登不上系统了，一直提示密码错误。
```

### 7.2 Agent 调用视图匹配接口

```json
{
  "tool": "match_knowledge_view",
  "input": {
    "user_question": "我今天突然登不上系统了，一直提示密码错误",
    "product_id": "main_app",
    "customer_context": {
      "customer_level": "普通客户",
      "support_level": "L1"
    }
  }
}
```

返回：

```json
{
  "matched_view_id": "view_login_issue",
  "view_name": "登录问题排查手册",
  "confidence": 0.94,
  "trigger_reason": "命中登录失败与密码错误场景"
}
```

---

### 7.3 Agent 首次调用“快速排查”

```json
{
  "tool": "get_view_section",
  "input": {
    "view_id": "view_login_issue",
    "section": "快速排查"
  }
}
```

返回：

```json
{
  "section": "快速排查",
  "type": "checklist",
  "content": [
    "检查网络连接是否正常",
    "确认账号密码输入正确（注意大小写）",
    "查看账户是否被锁定或过期"
  ],
  "source_refs": ["ki_001"]
}
```

Agent 面向用户回复：

```text
你这个问题属于登录失败场景，我们先做 3 个快速排查：

1. 先确认当前网络是否正常，可以尝试刷新页面或切换网络。
2. 再确认账号和密码是否输入正确，特别注意大小写和空格。
3. 如果仍然失败，需要确认账号是否被锁定或过期。

你先试一下前两步，并告诉我页面提示的完整错误信息。
```

---

### 7.4 用户反馈仍未解决，Agent 展开自助操作指引

用户反馈：

```text
网络没问题，密码也确认了，但还是提示密码错误。
```

Agent 调用：

```json
{
  "tool": "get_view_section",
  "input": {
    "view_id": "view_login_issue",
    "section": "自助操作指引",
    "reason": "快速排查后仍未解决，且错误提示为密码错误"
  }
}
```

Agent 回复：

```text
下一步建议先重置密码：

1. 点击登录页的「忘记密码」
2. 使用绑定手机号完成验证
3. 设置新密码后重新登录

重置后如果仍然失败，把新的错误提示发我。
```

---

### 7.5 用户仍未解决，Agent 调用相似案例

用户反馈：

```text
重置了还是不行，页面一直转圈。
```

Agent 调用：

```json
{
  "tool": "get_similar_cases",
  "input": {
    "view_id": "view_login_issue",
    "problem_description": "重置密码后仍无法登录，页面一直转圈",
    "top_k": 3
  }
}
```

返回：

```json
{
  "cases": [
    {
      "title": "某客户登录异常处理",
      "summary": "DNS 解析问题导致无法连接认证服务器",
      "match_score": 0.92,
      "solution": "切换 DNS 或检查公司内网代理设置",
      "source_refs": ["ki_004"]
    }
  ]
}
```

Agent 回复：

```text
这个现象和一个历史案例比较相似：可能不是密码问题，而是认证服务器连接异常。

请再确认两点：

1. 是否在公司内网或 VPN 环境下登录？
2. 是否可以换一个网络，例如手机热点，再尝试登录？

如果换网络后可以登录，大概率是当前网络或 DNS 解析问题。
```

---

### 7.6 仍未解决，Agent 触发升级规则

用户反馈：

```text
我换了手机热点也不行。
```

Agent 调用升级规则：

```json
{
  "tool": "get_escalation_rule",
  "input": {
    "view_id": "view_login_issue",
    "support_level": "L1",
    "completed_steps": [
      "检查网络",
      "确认账号密码",
      "重置密码",
      "切换网络",
      "参考相似案例"
    ],
    "still_unresolved": true
  }
}
```

返回：

```json
{
  "action": "提交工单升级至 L2 技术支持",
  "condition": "已尝试上述所有步骤仍无法解决",
  "sla": "30 分钟内响应",
  "required_info": [
    "账号",
    "错误截图",
    "发生时间",
    "网络环境",
    "已尝试步骤"
  ],
  "source_refs": ["ki_005"]
}
```

Agent 回复：

```text
这个问题已经满足升级条件，我建议转给 L2 技术支持处理。

为了避免你重复描述，我会整理一份排查记录：

- 问题：登录失败，重置密码后仍无法登录
- 已尝试：检查网络、确认密码、重置密码、切换网络、参考相似案例
- 当前结果：仍无法登录
- 需要补充：错误截图、账号、发生时间

你把错误截图发我后，就可以生成完整的升级工单内容。
```

---

## 8. 建议补充 agent_policy 字段

为了让 Agent 更稳定地调用第三层视图，建议在视图配置中补充 `agent_policy` 字段。

示例：

```yaml
agent_policy:
  execution_mode: progressive_troubleshooting
  default_start_section: "快速排查"

  progression_rules:
    - condition: "no_error_message"
      action: "ask_for_error_message"

    - condition: "quick_check_not_completed"
      action: "guide_quick_check"

    - condition: "quick_check_completed AND still_unresolved AND error_related_to_password"
      action: "open_section:自助操作指引"

    - condition: "self_service_completed AND still_unresolved"
      action: "open_section:相似案例"

    - condition: "all_steps_completed AND still_unresolved"
      action: "open_section:仍未解决？"

    - condition: "escalation_condition_met"
      action: "create_L2_ticket"

  conversation_rules:
    - "一次只给用户 1-3 个排查动作"
    - "优先使用快速排查内容"
    - "不要默认展开原理说明"
    - "每次回复都要说明当前处于哪一步"
    - "升级前必须整理已尝试步骤"
```

这个字段的作用是：

- 告诉 Agent 从哪一段开始；
- 告诉 Agent 什么情况下进入下一段；
- 告诉 Agent 什么情况下升级；
- 约束 Agent 的对话节奏；
- 避免 Agent 一次性倾倒所有知识。

---

## 9. 更适合 Agent 调用的完整视图结构

如果要让第三层视图真正服务于 Agent，不建议只描述组装规则，还应同时描述输入、输出、策略、动作。

推荐结构如下：

```yaml
problem_troubleshooting_view:
  view_id: view_login_issue
  view_name: "登录问题排查手册"
  view_type: troubleshooting_playbook

  applicable_scenario:
    description: "用户反馈登录相关问题"
    trigger_keywords: ["登录", "无法登录", "登录失败", "密码错误", "登不上"]
    semantic_intents: ["login_failure", "password_error", "account_access_issue"]

  input_schema:
    required:
      - user_question
    optional:
      - user_id
      - product_id
      - account_status
      - error_message
      - customer_level
      - network_environment

  output_schema:
    - diagnosis_result
    - next_step
    - user_reply
    - required_user_info
    - escalation_action
    - source_refs

  assembly_rules:
    - section: "快速排查"
      filter: "type='排查步骤' AND tags包含'登录问题'"
      priority: 1
      default_state: expanded

    - section: "自助操作指引"
      filter: "type='操作手册' AND tags包含'登录问题'"
      priority: 2
      default_state: collapsed

    - section: "为什么登录会失败？"
      filter: "type='背景知识' AND tags包含'登录问题'"
      priority: 3
      default_state: collapsed

    - section: "相似案例"
      filter: "type='历史案例' AND tags包含'登录问题'"
      priority: 4
      default_state: collapsed
      ranking: "semantic_match_score DESC"

    - section: "仍未解决？"
      filter: "type='升级规则' AND tags包含'L1支持'"
      priority: 5
      default_state: collapsed

  agent_policy:
    execution_mode: "progressive_troubleshooting"
    default_start_section: "快速排查"

    progression_rules:
      - condition: "no_error_message"
        action: "ask_for_error_message"

      - condition: "quick_check_not_completed"
        action: "guide_quick_check"

      - condition: "quick_check_completed AND still_unresolved AND error_related_to_password"
        action: "open_section:自助操作指引"

      - condition: "self_service_completed AND still_unresolved"
        action: "open_section:相似案例"

      - condition: "all_steps_completed AND still_unresolved"
        action: "open_section:仍未解决？"

      - condition: "escalation_condition_met"
        action: "create_L2_ticket"

    conversation_rules:
      - "一次只给用户 1-3 个排查动作"
      - "优先使用快速排查内容"
      - "不要默认展开原理说明"
      - "每次回复都要说明当前处于哪一步"
      - "升级前必须整理已尝试步骤"

  actions:
    - action_id: create_L2_ticket
      name: "提交工单升级至 L2 技术支持"
      required_fields:
        - user_id
        - issue_summary
        - error_message
        - completed_steps
        - screenshots
      sla: "30 分钟内响应"
```

---

## 10. 技术实现上的关键设计点

### 10.1 第三层视图不是静态页面，而是可调用结构

第三层视图既可以用于前端展示，也可以作为 Agent 的工具调用对象。

因此，第三层需要同时满足：

- 人能看懂；
- Agent 能调用；
- Workflow 能编排；
- API 能返回结构化结果；
- 来源能追溯；
- 状态能记录。

---

### 10.2 渐进式披露对 Agent 同样重要

渐进式披露不只是 UI 设计，也是 Agent 的上下文控制策略。

它可以帮助 Agent：

- 减少一次性读取过多知识；
- 避免把低优先级内容提前暴露；
- 降低上下文噪音；
- 按问题严重程度逐步推进；
- 更接近真实客服/技术支持流程。

---

### 10.3 source_refs 是可解释性的基础

每个 section 都应该保留 `source_refs`，用于追溯到第二层知识单元。

这样可以实现：

- 回答可追溯；
- 结论可审计；
- 知识可更新；
- 错误可定位；
- 后续可人工校验。

---

### 10.4 agent_policy 是 Agent 稳定执行的关键

如果只有内容分区，Agent 仍然需要自己判断流程推进方式。

加入 `agent_policy` 后，第三层视图就不只是“知识结构”，而是“任务执行策略”。

这会显著提升 Agent 在以下方面的稳定性：

- 调用顺序；
- 对话节奏；
- 条件判断；
- 升级时机；
- 输出格式；
- 异常处理。

---

## 11. 总结

第三层应用知识视图之所以适合 Agent 调用，是因为它将知识从“可检索内容”升级为“可调用能力”。

它提前完成了：

```text
怎么找
找哪些
怎么筛
怎么拼
按什么顺序使用
什么情况下升级
用什么证据支撑
以什么格式输出
```

因此，Agent 不再是从文档里临时找答案，而是可以调用一个已经设计好的业务处理流程，按步骤、按条件、按证据推进问题解决。

可以用一句话概括：

> 第一层是原材料，第二层是零件，第三层是面向任务的工具箱；Agent 调用第三层，本质上是在调用一个可执行的业务知识包。