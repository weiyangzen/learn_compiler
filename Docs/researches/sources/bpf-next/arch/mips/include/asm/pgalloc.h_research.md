# Research: sources/bpf-next/arch/mips/include/asm/pgalloc.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pgalloc.h`
- Purpose: MIPS page-table allocation/population helpers layered over generic `pgalloc`.
- Key symbols: `pmd_populate_kernel()`, `pmd_populate()`, `pud_populate()`, `p4d_populate()`, `pmd_alloc_one()`, `pud_alloc_one()`, plus extern initializers `pmd_init()`, `pgd_init()`, `pgd_alloc()`.
- Dependencies/integration/risk: depends on generic pagetable alloc/ctor APIs and folded-level config macros; integrates with MM/TLB teardown via `tlb_remove_ptdesc`. Risk points are ctor/free symmetry and folded-level conditionals, especially for PMD/PUD allocation paths.
