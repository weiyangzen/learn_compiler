# Research: sources/bpf-next/arch/alpha/include/asm/pgtable.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/pgtable.h`
Purpose: Alpha page-table geometry, PTE bit definitions, protection macros, swap encoding, and basic page-table walkers. Key symbols: `PMD_SHIFT/PGDIR_SHIFT`, `_PAGE_*`, `PAGE_*` protections, `PHYS_TWIDDLE()`, `pfn_pte()`, `pte_*` state transforms, `pmd_offset()`, `pte_offset_kernel()`, swap helpers. Depends on `asm/page.h`, `asm/processor.h`, `asm/setup.h`, page-table-check, and SMP barriers. Risks/study: Alpha uses software-managed accessed/dirty semantics, `PHYS_TWIDDLE()` is a compatibility hack for buggy userspace on some EV6-class systems, and pointer-chasing walkers need `smp_rmb()` for dependent-load ordering.
