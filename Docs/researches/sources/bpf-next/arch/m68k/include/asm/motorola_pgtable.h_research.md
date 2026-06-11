# Research: sources/bpf-next/arch/m68k/include/asm/motorola_pgtable.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/motorola_pgtable.h`
Purpose: descriptor encoding and PTE/PMD/PUD helpers for non-ColdFire, non-Sun3 MMUs. Key symbols: `_PAGE_*`, `_TABLE_MASK`, cache-mode globals, `PAGE_*`, `pmd_set()/pud_set()`, swap encoding. Integration/risk/study: selected by `pgtable_mm.h`; cache-mode behavior depends on CPU family and values initialized in `head.S`, so this header is tightly coupled to early boot.
