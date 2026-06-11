# Research: sources/bpf-next/include/linux/group_cpus.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/group_cpus.h`
- Purpose: declaration for evenly partitioning CPUs into groups.
- Important symbols/config: single API `group_cpus_evenly(unsigned int numgrps, unsigned int *nummasks)` returning `struct cpumask *`.
- Dependencies/integration: depends on CPU and cpumask infrastructure.
- Risks: ownership/allocation semantics are not visible here.
- Study notes: very thin helper header; useful only together with implementation or callers.
