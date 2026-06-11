# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/trace.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/trace.json`
Defines a small trace/debug event surface via architected aliases: `TRB_WRAP`, `TRB_TRIG`, `TRCEXTOUT0`, and `CTI_TRIGOUT4`. Its integration role is likely to expose trace/CTI events through the same PMU-event infrastructure used for performance counters. Risk is low; it is orthogonal to most compute/cache metrics.
