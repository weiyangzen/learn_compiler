# Research: sources/bpf-next/arch/sparc/kernel/cpumap.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/cpumap.h`
Purpose: public interface for the CPU distribution mapper. Important symbols: `cpu_map_rebuild()`, `map_to_cpu()`, and `cpu_map_init()` with SMP/no-SMP branches. Integration/risk/study: thin wrapper; on UP it collapses to `raw_smp_processor_id()`.
