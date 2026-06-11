# Research: sources/bpf-next/arch/microblaze/include/asm/pgalloc.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/pgalloc.h`
Purpose: page-table allocation API glue. It declares `pte_alloc_one_kernel`, `__bad_pte`, sets `pgd_alloc(mm)` to `__pgd_alloc(mm, 0)`, and defines `pmd_populate*` as direct physical/virtual pointer stores. Integration role is the arch-specific piece above generic pgalloc.
