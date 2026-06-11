# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/memory.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/memory.json`
Purpose: X2 memory file with alignment and MTE extensions. New important entries are `LDST_ALIGN_LAT`, `LD_ALIGN_LAT`, `ST_ALIGN_LAT`, and `MEM_ACCESS_CHECKED{,_RD,_WR}` for tag-checked accesses. Integration broadens memory diagnostics into alignment and Memory Tagging Extension visibility; risk is that “checked” and latency events are count-per-cycle style names whose exact increment model is not restated here.
