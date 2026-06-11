# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/stall.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/stall.json`
Purpose: N3 stall file is the richest visible stall taxonomy. It keeps total/slot/frontend/backend signals and adds many cause-specific counters such as `STALL_FRONTEND_MEMBOUND`, `STALL_FRONTEND_FLOW`, `STALL_FRONTEND_FLUSH`, `STALL_BACKEND_TLB`, `STALL_BACKEND_BUSY`, and `STALL_BACKEND_RENAME`. Integration is the backbone of N3 topdown metrics; risk is that these counters are interrelated subsets and should not be summed blindly without knowing partition properties.
