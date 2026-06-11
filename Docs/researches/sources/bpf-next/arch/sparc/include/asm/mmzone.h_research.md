# Research: sources/bpf-next/arch/sparc/include/asm/mmzone.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mmzone.h`
- Purpose: NUMA lookup externs for sparc64.
- Key symbols/config: `numa_cpu_lookup_table[]` and `numa_cpumask_lookup_table[]` under `CONFIG_NUMA`.
- Dependencies/integration: NUMA-aware scheduling/memory code can query CPU-to-node mappings through these arrays.
- Risks/study notes: declaration-only header.
