# Research: sources/bpf-next/arch/mips/mm/pgtable-64.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/pgtable-64.c`
- Purpose: 64-bit MIPS page table bootstrap for non-/semi-folded multi-level tables.
- Important symbols/config: `pgd_init()` chooses the invalid lower-level table pointer based on `__PAGETABLE_PUD_FOLDED`/`__PAGETABLE_PMD_FOLDED`; `pmd_init()` and `pud_init()` populate invalid next-level tables and `pmd_init()` is exported; `pagetable_init()` initializes `swapper_pg_dir`, invalid tables, and fixed mappings. `set_pmd_at()` is again a raw assignment under THP.
- Dependencies/integration: depends on architecture folding configuration and the boot-time globals `invalid_pud_table`, `invalid_pmd_table`, `invalid_pte_table`, `swapper_pg_dir`.
- Risks/study notes: the unrolled `do { ... p += 8 ... } while (p != end)` loops assume exact table sizes. This file is the 64-bit counterpart to `pgtable-32.c`, but it additionally seeds shared invalid PUD/PMD tables.
