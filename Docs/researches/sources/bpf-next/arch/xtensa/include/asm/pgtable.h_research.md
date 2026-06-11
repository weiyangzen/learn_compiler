# Research: sources/bpf-next/arch/xtensa/include/asm/pgtable.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/pgtable.h`
Purpose: Xtensa MMU/noMMU page-table contract. Key symbols: folded 2-level layout (`PGDIR_SHIFT`, `PTRS_PER_*`), PTE bit encoding (`_PAGE_*`, `PAGE_*`), swap encoding helpers, TLB/cache hooks (`update_pte`, `update_mmu_*`). Dependencies: Xtensa cache/MMU geometry from `page.h`, `kmem_layout.h`, `XCHAL_*`. Integration role: core arch MM, fault, swap, and TLB code rely on these exact encodings and assembler helpers. Risks/study notes: hardware-version split for `_PAGE_NONE`/`pte_present`, aliasing-sensitive `_PAGE_DIRECTORY`, and the software-maintained dirty/young/write state are easy sources of subtle faults.
