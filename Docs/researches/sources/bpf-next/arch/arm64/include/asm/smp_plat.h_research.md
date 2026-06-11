# Research: sources/bpf-next/arch/arm64/include/asm/smp_plat.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/smp_plat.h`
Purpose: SMP platform helper data around MPIDR hashing and logical-index lookup. It exposes `struct mpidr_hash`, `mpidr_hash_size()`, and `get_logical_index()` as a linear search over `cpu_logical_map()`. Study note: lookup is simple but O(nr_cpu_ids), so large-system scalability depends on other indexing structures outside this header.
