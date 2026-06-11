# Research: sources/bpf-next/arch/sparc/kernel/cpumap.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/cpumap.c`
Purpose: build a CPU-topology tree and map abstract work indices to CPUs with Niagara-aware spreading. Important symbols: `cpuinfo_tree`/`cpuinfo_node`, `build_cpuinfo_tree()`, rover iteration logic, `map_to_cpu()`, `cpu_map_rebuild()`, and Niagara vs generic traversal policies. Integration/risk/study: this is scheduler/placement support code that depends on sorted CPU topology data in `__cpu_data`; if tree build fails it falls back to simple round robin.
