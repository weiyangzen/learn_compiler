# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/stall.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/stall.json`
Purpose: N2-v2 stall-event file with slot-aware topdown data. It defines `STALL_FRONTEND`, `STALL_BACKEND`, `STALL`, slot counters, and `STALL_BACKEND_MEM`, with descriptions linking cycles to slot occupancy. Integration is the core dependency for N2 topdown formulas; study note is that later N3 adds much finer sub-breakdowns not present here.
