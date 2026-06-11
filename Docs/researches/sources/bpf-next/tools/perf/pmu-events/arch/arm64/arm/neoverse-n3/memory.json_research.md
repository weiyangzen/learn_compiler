# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/memory.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/memory.json`
Purpose: N3 memory file with the richest visible scope. In addition to N2-v2’s access/alignment/MTE counters, it adds outstanding-per-cycle and fetch counters: `INST_FETCH_PERCYC`, `MEM_ACCESS_RD_PERCYC`, and `INST_FETCH`. Integration supports latency-style and frontend-demand analysis; risk is mixed count domains between per-cycle occupancy counters and transaction counters.
