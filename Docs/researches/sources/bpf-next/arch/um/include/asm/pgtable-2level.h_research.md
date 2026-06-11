# Research: sources/bpf-next/arch/um/include/asm/pgtable-2level.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/pgtable-2level.h`
- Purpose: 2-level page-table layout for 32-bit UML-like configurations.
- Important symbols: `PGDIR_SHIFT`, `PTRS_PER_*`, `pte_ERROR`/`pgd_ERROR`, `set_pmd()`, `pte_pfn()`, `pfn_pmd()`.
- Dependencies/integration: included by `pgtable.h` when `CONFIG_PGTABLE_LEVELS==2`.
- Risks/study notes: many helpers are stubs/trivial because there is no true PMD layer.
