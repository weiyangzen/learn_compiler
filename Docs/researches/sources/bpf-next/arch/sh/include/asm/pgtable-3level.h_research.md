# Research: sources/bpf-next/arch/sh/include/asm/pgtable-3level.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/pgtable-3level.h`
- Purpose/key symbols: Three-level page-table geometry for X2TLB/64-bit-PTE cases. Defines `pmd_t`, PMD sizing, pointer counts, `pud_pgtable()`, and minimal folded-PUD helpers.
- Dependencies/integration/risks: Used only for the extended MMU layout. Risk is that PUD support here is intentionally partial/folded, so callers must respect the expected generic inline usage pattern.
