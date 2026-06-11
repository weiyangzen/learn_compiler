# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/stall.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/stall.json`
This file defines Neoverse V3 pipeline stall taxonomy, including cycle-level and slot-level frontend/backend breakdowns plus custom issue-queue stall events. Important symbols are `STALL_FRONTEND`, `STALL_BACKEND`, `STALL_SLOT`, `STALL_BACKEND_MEMBOUND`, `STALL_FRONTEND_FLOW`, `STALL_BACKEND_BUSY`, `STALL_BACKEND_RENAME`, and custom `DISPATCH_STALL_*` events with explicit codes `0x15C`–`0x160`. It integrates directly into the topdown metrics tree; the main risk is overlap and nesting, since several stall counters are subsets of other stall counters and should not be summed indiscriminately.
