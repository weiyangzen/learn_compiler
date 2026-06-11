# Research: sources/bpf-next/arch/loongarch/mm/pgtable.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/pgtable.c`
- Purpose: page-table allocation/init routines, kernel page-table bootstrap, and simple virtual-to-page helpers.
- Important symbols: `pgd_alloc()`, `pgd_init()`, optional `pmd_init()/pud_init()`, `kernel_pte_init()`, `set_pmd_at()`, and `pagetable_init()`.
- Dependencies/integration: seeds new user PGDs from `init_mm` kernel half, uses invalid table sentinels, sets up PKMAP/fixmap on highmem builds, and exports helpers for other MM code.
- Risks: invalid-table model means “none” is sometimes a pointer to a sentinel table rather than zero; `set_pmd_at()` globally flushes all TLBs, which is correct but expensive.
- Study notes: understanding the invalid table arrays explains later folded-level and KASAN code.
