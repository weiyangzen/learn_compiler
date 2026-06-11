# Research: sources/bpf-next/arch/arc/include/asm/pgalloc.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/pgalloc.h`
Page-table allocation/population helpers. It defines `pmd_populate_kernel`, `pmd_populate`, `pgd_alloc`, and higher-level populate/free helpers for 3/4-level paging, with comments about variable page-table sizes and PAE40 constraints. Integration role is MM page-table construction. Risk: pointer-width assumptions are explicit, especially the cast of PTE tables to `unsigned long`.
