# Research: sources/bpf-next/arch/um/include/asm/pgtable-4level.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/pgtable-4level.h`
- Purpose: 4-level page-table layout for 64-bit UML.
- Important symbols: `PGDIR/PUD/PMD_*`, `PTRS_PER_*`, `pud_*`/`p4d_*` helpers, `pgd_needsync()`, `pte_pfn()`, `pfn_pmd()`.
- Dependencies/integration: included by `pgtable.h` when `CONFIG_PGTABLE_LEVELS==4`.
- Risks/study notes: `_PAGE_NEEDSYNC` is threaded through higher-level entries too, which is specific to UML’s deferred TLB synchronization model.
