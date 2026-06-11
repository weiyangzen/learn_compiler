# Research: sources/bpf-next/arch/um/include/asm/pgalloc.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/pgalloc.h`
- Purpose: page-table allocation/population helpers.
- Important symbols: `pmd_populate_kernel()`, `pmd_populate()`, `pgd_alloc()`, and TLB-page-table free macros.
- Dependencies/integration: used by generic MM code with UML page-table formats.
- Risks/study notes: kernel/user population paths differ because UML sometimes stores raw physical addresses and sometimes PFNs from `struct page`.
