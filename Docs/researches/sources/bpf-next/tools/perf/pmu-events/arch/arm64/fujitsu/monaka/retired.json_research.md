# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/retired.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/retired.json`
Defines Monaka retirement-oriented architected aliases: software increment, instruction retired, context ID write, branch retired, branch mispredict retired, `OP_RETIRED`, and `UOP_RETIRED`. These are foundational denominators for IPC, branch quality, and speculative-vs-retired comparisons. Risk is conceptual: `OP_RETIRED` and `UOP_RETIRED` are both micro-op flavored and easy to confuse without ARM PMU context.
