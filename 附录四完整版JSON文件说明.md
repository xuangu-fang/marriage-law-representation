# 附录四 完整版 JSON 文件索引（精简版）

本附录仅保留“文件索引 + 最小关键片段”，用于支持复核而不增加阅读负担。完整版源码请直接查阅同目录原始 JSON 文件。

---

## 一、文件索引（与正文对应）

| 文件名 | 用途 | 对应正文 |
|---|---|---|
| `relationship_sequence_schema.json` | 关系序列结构规范 | 第三部分 |
| `dowry_rules.json` | 规则结构规范 | 第四部分 |
| `case_example.json` | M1 -> L2 实例 | 第五部分 |
| `case_example_1.json` | M0 -> L3 实例 | 第五部分 |
| `case_example_3.json` | M3 -> L0 实例 | 第五部分 |

---

## 二、最小关键片段（仅保留 2 处）

### 1) 结构规范片段（`relationship_sequence_schema.json`）

```json
{
  "required": ["case_id", "events", "states", "metadata"],
  "properties": {
    "events": {"type": "array"},
    "states": {"type": "array"},
    "evaluation": {
      "properties": {
        "marriage_goal_level": {"enum": ["M0", "M1", "M2", "M3"]},
        "return_level": {"enum": ["L0", "L1", "L2", "L3"]}
      }
    }
  }
}
```

含义：关系序列对象至少包含事件、状态与层级化评价，从而保证“过程可表示、结果可比对”。

### 2) 执行结果片段（`case_example_3.json`）

```json
{
  "case_id": "CASE_2024_003",
  "basic_facts": {
    "marriage_registered": false,
    "cohabitation_duration": "长",
    "childbirth": true
  },
  "rule_execution": {
    "sequence_evaluation": {"marriage_goal_level": "M3"},
    "final_result": {"return_level": "L0"}
  }
}
```

含义：示例体现“未登记但长期共同生活并生育”可被序列化评价为 M3，并映射为 L0（不予返还）。

---

## 三、复核说明

- 本附录为论文展示版，仅呈现最小必要信息。  
- 完整源码均保留在原文件：`relationship_sequence_schema.json`、`dowry_rules.json`、`case_example.json`、`case_example_1.json`、`case_example_3.json`。  
- 建议按“结构规范 -> 规则规范 -> 案例实例”的顺序核对。  
# 附录四 完整版 JSON 文件索引与关键片段

本附录用于说明本文对应的完整版 JSON 文件体系，但不再逐行粘贴全部源码。考虑论文阅读效率，正文与附录一至附录三已经提供了方法说明与最小示例；本附录进一步给出文件索引、结构要点和关键片段，以支持复核。  

完整版源码均保留在同目录原始文件中：`relationship_sequence_schema.json`、`dowry_rules.json`、`case_example.json`、`case_example_1.json`、`case_example_3.json`。

---

## 一、文件索引（与正文对应）

| 文件名 | 文件类型 | 主要作用 | 对应正文部分 |
|---|---|---|---|
| `relationship_sequence_schema.json` | 结构规范 | 定义关系序列对象字段与约束 | 第三部分 |
| `dowry_rules.json` | 规则规范 | 定义进入规则、序列评价、映射、修正规则 | 第四部分 |
| `case_example.json` | 实例数据 | M1 -> L2 的完整执行样例 | 第五部分 |
| `case_example_1.json` | 实例数据 | M0 -> L3 的完整执行样例 | 第五部分 |
| `case_example_3.json` | 实例数据 | M3 -> L0 的完整执行样例 | 第五部分 |

---

## 二、关键结构片段（节选）

### A. `relationship_sequence_schema.json`（关系序列对象规范）

```json
{
  "$id": "https://legal-ai.org/schemas/relationship_sequence.json",
  "title": "关系序列（Relationship Sequence）",
  "type": "object",
  "required": ["case_id", "events", "states", "metadata"],
  "properties": {
    "events": {
      "type": "array",
      "items": {
        "required": ["event_id", "event_type", "timestamp", "description"]
      }
    },
    "states": {
      "type": "array",
      "items": {
        "required": ["state_id", "state_type", "start_time", "end_time"]
      }
    },
    "evaluation": {
      "properties": {
        "marriage_goal_level": { "enum": ["M0", "M1", "M2", "M3"] },
        "return_level": { "enum": ["L0", "L1", "L2", "L3"] }
      }
    }
  }
}
```

说明：该文件用于约束“事件-状态-评价”三层结构，使关系过程可被验证。

### B. `dowry_rules.json`（规则对象规范）

```json
{
  "$id": "https://legal-ai.org/schemas/dowry_rules.json",
  "title": "彩礼返还判断规则定义",
  "required": ["rule_id", "rule_set_name", "version", "rule_layers"],
  "properties": {
    "rule_layers": {
      "required": [
        "entry_rules",
        "sequence_evaluation_rules",
        "mapping_rules",
        "correction_rules"
      ]
    }
  }
}
```

说明：该文件定义了“规则进入 -> 序列评价 -> 映射输出 -> 修正”的分层规则容器。

### C. `case_example.json`（M1 -> L2）

```json
{
  "case_id": "CASE_2024_001",
  "basic_facts": {
    "marriage_registered": true,
    "cohabitation_duration": "短",
    "childbirth": false
  },
  "rule_execution": {
    "sequence_evaluation": {
      "marriage_goal_level": "M1"
    },
    "final_result": {
      "return_level": "L2"
    }
  }
}
```

说明：展示“已登记但仅短期共同生活”对应的中度返还层级。

### D. `case_example_1.json`（M0 -> L3）

```json
{
  "case_id": "CASE_2024_002",
  "basic_facts": {
    "marriage_registered": true,
    "cohabitation_duration": "极短",
    "childbirth": false
  },
  "rule_execution": {
    "sequence_evaluation": {
      "marriage_goal_level": "M0"
    },
    "final_result": {
      "return_level": "L3"
    }
  }
}
```

说明：展示“登记后即短期破裂”对应的大比例返还层级。

### E. `case_example_3.json`（M3 -> L0）

```json
{
  "case_id": "CASE_2024_003",
  "basic_facts": {
    "marriage_registered": false,
    "cohabitation_duration": "长",
    "childbirth": true
  },
  "rule_execution": {
    "sequence_evaluation": {
      "marriage_goal_level": "M3"
    },
    "final_result": {
      "return_level": "L0"
    }
  }
}
```

说明：展示“未登记但长期共同生活并生育”对应的不返还层级。

