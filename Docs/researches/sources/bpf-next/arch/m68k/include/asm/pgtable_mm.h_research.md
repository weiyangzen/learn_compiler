# Research: sources/bpf-next/arch/m68k/include/asm/pgtable_mm.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/pgtable_mm.h`
Purpose: generic m68k MMU page-table geometry plus per-backend inclusion. Key symbols: `PMD_SHIFT/PGDIR_SHIFT`, `PTRS_PER_*`, `KMAP_*`, `VMALLOC_*`, `set_pte()`, `pgprot_noncached()`, empty `update_mmu_cache_range()`. Integration/risk/study: this file defines the common VM layout and then pulls in `sun3_pgtable.h`, `mcf_pgtable.h`, or `motorola_pgtable.h`; cacheability logic is one of the main cross-backend differences.
