# Research: sources/bpf-next/arch/sparc/include/asm/pgtable_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pgtable_64.h`
Purpose: full sparc64 page-table/TTE definition layer for SUN4U and SUN4V. It defines virtual layout constants, TTE bitfields for both hardware formats, inline PTE/PMD/PUD mutation/query helpers, hugepage handling, swap encoding with `_PAGE_SWP_EXCLUSIVE`, ADI/MCD tag save-restore hooks, `untagged_addr`, user access permission tests, and TLB batching hooks via `maybe_tlb_batch_add()`. Dependencies include `spitfire.h`, `adi.h`, `processor.h`, `tlbflush.h`, and various patch sections (`.sun4v_*_patch`); integration is with essentially all sparc64 MM, fault, hugepage, and ADI code. Risk is high: the inline asm selects masks by CPU family via runtime patching, so bit misuse or misunderstanding of SUN4U vs SUN4V semantics is an easy source of subtle faults.
