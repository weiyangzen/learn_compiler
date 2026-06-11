# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/memory.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/memory.json`
Purpose: N1 memory-access and error file. It exposes `MEM_ACCESS*`, `MEMORY_ERROR`, and `REMOTE_ACCESS` with precise descriptions about LSU-issued transactions, atomic participation, and remote-mesh sourcing. Integration is for memory traffic and fault diagnostics; risk is that access counts can reflect split transactions rather than source-language loads/stores.
