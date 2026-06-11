# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/stall.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/stall.json`
Purpose: N1 high-level stall counters. It only defines `STALL_FRONTEND` and `STALL_BACKEND`, with descriptions stating “all frontend/backend slots were empty” when each counts. Integration is for coarse cycle-accounting metrics; risk is that there are no slot-count complements in this file, unlike later cores.
