# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/trace.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/trace.json`
Purpose: X2 trace/trigger event aliases rather than execution-performance counters. Important symbols are `TRB_WRAP`, `TRCEXTOUT0-3`, and `CTI_TRIGOUT4-7`. Integration is with trace buffer/ETE/CTI observability in perf; risk is that these events are control/debug oriented and easy to misuse in throughput analyses.
