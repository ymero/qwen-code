# /insight 指令工作原理分析文档

## 对话回顾

本文档记录了与 AI 助手关于 Qwen Code `/insight` 指令工作原理的分析过程。

---

## 一、/insight 指令概述

`/insight` 是 Qwen Code (原 Cursor) 的内置命令，用于从用户的聊天历史中生成个性化的编程洞察报告，并以 HTML 形式在浏览器中展示。

### 核心文件

| 文件路径 | 职责 |
|---------|------|
| `packages/cli/src/ui/commands/insightCommand.ts` | 命令入口，UI交互 |
| `packages/cli/src/services/insight/generators/StaticInsightGenerator.ts` | 流程协调，文件输出 |
| `packages/cli/src/services/insight/generators/DataProcessor.ts` | 数据处理，LLM分析 |
| `packages/cli/src/services/insight/generators/TemplateRenderer.ts` | HTML模板渲染 |
| `packages/core/src/core/prompts.ts` | Prompt 模板定义 |

---

## 二、LLM 调用方式

### 结论：不是一次完成提交，而是分两个阶段多次调用

| 阶段 | LLM 调用次数 | 数据范围 |
|------|-------------|----------|
| 会话分析 | ≤50次 (每次一个会话) | 原始聊天记录 |
| 定性洞察 | 8次 (并行) | 聚合后的统计数据 |

**总计最多 58 次 LLM 调用**，有缓存机制，实际可能更少。

---

## 三、Prompt 完整内容

### 阶段一：会话分析 (Session Analysis)

每个会话独立调用一次 LLM。

#### 1. Prompt 模板

```python
Analyze this Qwen Code session and extract structured facets.

CRITICAL GUIDELINES:

1. **goal_categories**: Count ONLY what the USER explicitly asked for.
   - DO NOT count Qwen's autonomous codebase exploration
   - DO NOT count work Qwen decided to do on its own
   - ONLY count when user says "can you...", "please...", "I need...", "let's...
   - POSSIBLE CATEGORIES (but be open to others that appear in the data):
      - bug_fix
      - feature_request
      - debugging
      - test_creation
      - code_refactoring
      - documentation_update

2. **user_satisfaction_counts**: Base ONLY on explicit user signals.
   - "Yay!", "great!", "perfect!" → happy
   - "thanks", "looks good", "that works" → satisfied
   - "ok, now let's..." (continuing without complaint) → likely_satisfied
   - "that's not right", "try again" → dissatisfied
   - "this is broken", "I give up" → frustrated

3. **friction_counts**: Be specific about what went wrong.
   - misunderstood_request: Qwen interpreted incorrectly
   - wrong_approach: Right goal, wrong solution method
   - buggy_code: Code didn't work correctly
   - user_rejected_action: User said no/stop to a tool call
   - excessive_changes: Over-engineered or changed too much

4. If very short or just warmup, use warmup_minimal for goal_category
```

#### 2. 会话消息格式化逻辑

```typescript
// DataProcessor.ts 第51-83行
private formatRecordsForAnalysis(records: ChatRecord[]): string {
  let output = '';
  const sessionStart = records.length > 0 ? new Date(records[0].timestamp) : new Date();

  output += `Session: ${records[0]?.sessionId || 'unknown'}\n`;
  output += `Date: ${sessionStart.toISOString()}\n`;
  output += `Duration: ${records.length} turns\n\n`;

  for (const record of records) {
    if (record.type === 'user') {
      const text = record.message?.parts?.map((p) => ('text' in p ? p.text : '')).join('') || '';
      output += `[User]: ${text}\n`;
    } else if (record.type === 'assistant') {
      if (record.message?.parts) {
        for (const part of record.message.parts) {
          if ('text' in part && part.text) {
            output += `[Assistant]: ${part.text}\n`;
          } else if ('functionCall' in part) {
            const call = part.functionCall;
            if (call) {
              output += `[Tool: ${call.name}]\n`;
            }
          }
        }
      }
    }
  }
  return output;
}
```

#### 3. Prompt 组装方式

```typescript
// DataProcessor.ts 第195-196行
const sessionText = this.formatRecordsForAnalysis(records);
const prompt = `${getInsightPrompt('analysis')}\n\nSESSION:\n${sessionText}`;
```

#### 4. 完整 Prompt 示例

```
┌─────────────────────────────────────────────────────────────────┐
│  getInsightPrompt('analysis')                                   │
│  ====================                                            │
│  Analyze this Qwen Code session and extract structured facets.  │
│                                                                 │
│  CRITICAL GUIDELINES:                                          │
│                                                                 │
│  1. **goal_categories**: Count ONLY what the USER explicitly    │
│     asked for...                                                │
│                                                                 │
│  2. **user_satisfaction_counts**: Base ONLY on explicit        │
│     user signals...                                            │
│                                                                 │
│  3. **friction_counts**: Be specific about what went wrong... │
│                                                                 │
│  4. If very short or just warmup, use warmup_minimal...       │
├─────────────────────────────────────────────────────────────────┤
│  SESSION:                                                       │
│  ================                                               │
│  Session: abc123-session-id                                     │
│  Date: 2025-02-15T10:30:00.000Z                               │
│  Duration: 12 turns                                             │
│                                                                 │
│  [User]: 我想修复这个bug，用户登录后token没有正确保存           │
│  [Tool: Read]                                                  │
│  [Tool: Edit]                                                  │
│  [Assistant]: 我找到了问题...                                   │
│  [User]: 谢谢，现在可以了                                       │
└─────────────────────────────────────────────────────────────────┘
```

#### 5. 返回的 JSON Schema

```json
{
  "underlying_goal": "What the user fundamentally wanted to achieve",
  "goal_categories": { "bug_fix": 1, "feature_request": 2 },
  "outcome": "fully_achieved" | "mostly_achieved" | "partially_achieved" | "not_achieved" | "unclear_from_transcript",
  "user_satisfaction_counts": { "happy": 1, "satisfied": 2 },
  "Qwen_helpfulness": "unhelpful" | "slightly_helpful" | "moderately_helpful" | "very_helpful" | "essential",
  "session_type": "single_task" | "multi_task" | "iterative_refinement" | "exploration" | "quick_question",
  "friction_counts": { "misunderstood_request": 1 },
  "friction_detail": "One sentence describing friction or empty",
  "primary_success": "none" | "fast_accurate_search" | "correct_code_edits" | "good_explanations" | "proactive_help" | "multi_file_changes" | "good_debugging",
  "brief_summary": "One sentence: what user wanted and whether they got it"
}
```

---

### 阶段二：定性洞察 (Qualitative Insights)

在所有会话分析完成后，基于聚合数据调用 8 次 LLM。

#### 1. 通用数据准备

```typescript
// DataProcessor.ts 第678-759行
private prepareCommonPromptData(metrics, facets): string {
  // 聚合 facets 数据
  const goalsAgg = {...}
  const outcomesAgg = {...}
  const satisfactionAgg = {...}
  const frictionAgg = {...}
  const successAgg = {...}

  // 生成 session summaries
  const sessionSummaries = facets.map(f => `- ${f.brief_summary}`).join('\n');

  // 生成 friction details
  const frictionDetails = facets
    .filter(f => f.friction_detail)
    .map(f => `- ${f.friction_detail}`)
    .join('\n');

  return `DATA:
${JSON.stringify(dataObj, null, 2)}

SESSION SUMMARIES:
${sessionSummaries}

FRICTION DETAILS:
${frictionDetails}

USER INSTRUCTIONS TO Qwen:
None captured`;
}
```

#### 2. 通用数据内容示例

```json
{
  "sessions": 45,
  "analyzed": 45,
  "date_range": { "start": "2025-01-01", "end": "2025-03-03" },
  "messages": 1234,
  "hours": 42,
  "top_tools": [
    ["Read", 156], ["Edit", 98], ["Bash", 87], ["Glob", 65]
  ],
  "top_goals": [
    ["bug_fix", 15], ["feature_request", 12], ["debugging", 8], ["test_creation", 6]
  ],
  "outcomes": {
    "fully_achieved": 20,
    "mostly_achieved": 15,
    "partially_achieved": 8,
    "unclear_from_transcript": 2
  },
  "satisfaction": {
    "happy": 5,
    "satisfied": 25,
    "likely_satisfied": 10,
    "dissatisfied": 3,
    "frustrated": 2
  },
  "friction": {
    "misunderstood_request": 8,
    "wrong_approach": 5,
    "buggy_code": 6,
    "user_rejected_action": 3
  },
  "success": {
    "correct_code_edits": 15,
    "good_debugging": 8,
    "good_explanations": 10,
    "proactive_help": 5
  }
}
```

#### 3. 8 种 Prompt 模板

##### 3.1 impressive_workflows

```
Analyze this Qwen Code usage data and identify what's working well for this user. Use second person ("you").

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "intro": "1 sentence of context",
  "impressive_workflows": [
    {"title": "Short title (3-6 words)", "description": "2-3 sentences describing the impressive workflow or approach. Use 'you' not 'the user'."}
  ]
}

Include 3 impressive workflows.
```

##### 3.2 project_areas

```
Analyze this Qwen Code usage data and identify project areas.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "areas": [
    {"name": "Area name", "session_count": N, "description": "2-3 sentences about what was worked on and how Qwen Code was used."}
  ]
}

Include 4-5 areas. Skip internal QC operations.
```

##### 3.3 future_opportunities

```
Analyze this Qwen Code usage data and identify future opportunities.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "intro": "1 sentence about evolving AI-assisted development",
  "opportunities": [
    {"title": "Short title (4-8 words)", "whats_possible": "2-3 ambitious sentences about autonomous workflows", "how_to_try": "1-2 sentences mentioning relevant tooling", "copyable_prompt": "Detailed prompt to try"}
  ]
}

Include 3 opportunities. Think BIG - autonomous workflows, parallel agents, iterating against tests.
```

##### 3.4 friction_points

```
Analyze this Qwen Code usage data and identify friction points for this user. Use second person ("you").

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "intro": "1 sentence summarizing friction patterns",
  "categories": [
    {"category": "Concrete category name", "description": "1-2 sentences explaining this category and what could be done differently. Use 'you' not 'the user'.", "examples": ["Specific example with consequence", "Another example"]}
  ]
}

Include 3 friction categories with 2 examples each.
```

##### 3.5 memorable_moment

```
Analyze this Qwen Code usage data and find a memorable moment.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "headline": "A memorable QUALITATIVE moment from the transcripts - not a statistic. Something human, funny, or surprising.",
  "detail": "Brief context about when/where this happened"
}

Find something genuinely interesting or amusing from the session summaries.
```

##### 3.6 improvements

```
Analyze this Qwen Code usage data and suggest improvements.

## QC FEATURES REFERENCE (pick from these for features_to_try):
1. **MCP Servers**: Connect Qwen to external tools, databases, and APIs via Model Context Protocol.
2. **Custom Skills**: Reusable prompts you define as markdown files that run with a single /command.
3. **Headless Mode**: Run Qwen non-interactively from scripts and CI/CD.
4. **Task Agents**: Qwen spawns focused sub-agents for complex exploration or parallel work.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "Qwen_md_additions": [
    {"addition": "A specific line or block to add to QWEN.md", "why": "1 sentence explaining why", "prompt_scaffold": "Instructions for where to add"}
  ],
  "features_to_try": [
    {"feature": "Feature name", "one_liner": "What it does", "why_for_you": "Why this would help", "example_code": "Actual command"}
  ],
  "usage_patterns": [
    {"title": "Short title", "suggestion": "1-2 sentence summary", "detail": "3-4 sentences", "copyable_prompt": "A specific prompt"}
  ]
}

IMPORTANT: PRIORITIZE instructions that appear MULTIPLE TIMES in the user data.
```

##### 3.7 interaction_style

```
Analyze this Qwen Code usage data and describe the user's interaction style.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "narrative": "2-3 paragraphs analyzing HOW the user interacts with Qwen Code. Use second person 'you'. Describe patterns. Use **bold** for key insights.",
  "key_pattern": "One sentence summary of most distinctive interaction style"
}
```

##### 3.8 at_a_glance

```
You're writing an "At a Glance" summary for a Qwen Code usage insights report.

Use this 4-part structure:

1. **What's working** - What is the user's unique style and impactful things they've done.
2. **What's hindering you** - Split into (a) Qwen's fault and (b) user-side friction.
3. **Quick wins to try** - Specific Qwen Code features to try.
4. **Ambitious workflows for better models** - What workflows will become possible with better models.

Call respond_in_schema function with A VALID JSON OBJECT as argument:
{
  "whats_working": "(refer to instructions above)",
  "whats_hindering": "(refer to instructions above)",
  "quick_wins": "(refer to instructions above)",
  "ambitious_workflows": "(refer to instructions above)"
}
```

#### 4. Prompt 组装方式

```typescript
// DataProcessor.ts 第388-405行
const generate = async <T>(
  promptTemplate: string,
  schema: Record<string, unknown>,
): Promise<T> => {
  const prompt = `${promptTemplate}\n\n${commonData}`;
  // ... 调用 LLM
};
```

每个调用的组装方式：
```
prompt = getInsightPrompt(type) + "\n\n" + commonData
```

---

## 四、完整调用流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                    用户执行 /insight 命令                         │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  阶段一: 会话分析 (最多50次LLM调用)                               │
├─────────────────────────────────────────────────────────────────┤
│  for each session (max 50):                                     │
│    │                                                            │
│    ├─ 1. formatRecordsForAnalysis(records)                     │
│    │      └─> "Session: xxx\n[User]: ...\n[Assistant]: ..."    │
│    │                                                            │
│    ├─ 2. prompt = getInsightPrompt('analysis') + "\n\n" + SESSION│
│    │                                                            │
│    └─ 3. generateJson({ contents: [{ role: 'user', parts:    │
│           [{ text: prompt }] }], schema: INSIGHT_SCHEMA })      │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  阶段二: 定性洞察 (8次LLM调用，并发)                             │
├─────────────────────────────────────────────────────────────────┤
│  1. prepareCommonPromptData(metrics, facets)                   │
│      └─> commonData = "DATA:{...}\nSESSION_SUMMARIES:{...}\n  │
│          FRICTION_DETAILS:{...}"                                │
│                                                                  │
│  2. Promise.all([                                               │
│       generate(impressive_workflows),     // LLM 调用 #1         │
│       generate(project_areas),             // LLM 调用 #2         │
│       generate(future_opportunities),     // LLM 调用 #3         │
│       generate(friction_points),          // LLM 调用 #4         │
│       generate(memorable_moment),         // LLM 调用 #5         │
│       generate(improvements),             // LLM 调用 #6         │
│       generate(interaction_style),       // LLM 调用 #7         │
│       generate(at_a_glance),              // LLM 调用 #8         │
│     ])                                                            │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  生成 HTML 报告 + 浏览器打开                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 五、总结

| 阶段 | Prompt 来源 | Prompt 组装方式 |
|------|------------|----------------|
| 会话分析 | `getInsightPrompt('analysis')` | 模板 + `\n\n` + `SESSION:\n` + 格式化后的聊天记录 |
| 定性洞察 | 8 种不同模板 + 聚合统计数据 | 模板 + `\n\n` + `DATA:{JSON}\nSESSION_SUMMARIES:{...}\nFRICTION_DETAILS:{...}` |

### 关键特性

- **并发限制**: 最多 4 个并发 LLM 请求 (避免 429 错误)
- **超时设置**: 每个会话分析 10 分钟超时
- **缓存机制**: 已分析的会话结果会缓存到 `~/.qwen/insights/facets/`
- **进度反馈**: 实时显示处理进度和当前阶段

### 输出位置

- HTML 报告: `~/.qwen/insights/insight-YYYY-MM-DD.html`
- 最新报告: `~/.qwen/insights/insight.html`
- 缓存数据: `~/.qwen/insights/facets/*.json`

---

*文档创建时间: 2025-03-03*
