# Research: sources/bpf-next/arch/m68k/include/asm/mcf_pgtable.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcf_pgtable.h`
Purpose: ColdFire MMU/PTE encoding and inline page-table helpers. Key symbols: `CF_PAGE_*`, `CF_PAGE_MMUTR/MMUDR_*`, `PAGE_*`, swap-entry encoding, `pte_*` mutators, folded `pmd`; depends on `mcfmmu.h` and `page.h`. Integration/risk/study: this is the ColdFire-specific backend selected by `pgtable_mm.h`; fake dirty/accessed bits are software-only and must be masked before hardware programming.
