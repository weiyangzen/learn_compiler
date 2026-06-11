# Research: sources/bpf-next/arch/arm/mm/copypage-fa.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/copypage-fa.c`
Purpose: Faraday-specific optimized `copy_user_highpage` and `clear_user_highpage` implementations using inline CP15 cache maintenance during page copy/zero. Important symbols/config: `fa_copy_user_page()`, `fa_copy_user_highpage()`, `fa_clear_user_highpage()`, and exported selector table `fa_user_fns`; uses `kmap_atomic()` because pages may be highmem. Integration/risk/study notes: integrates through `struct cpu_user_fns` chosen at boot for this CPU; correctness depends on the embedded `mcr p15` cache-line clean/invalidate and final write-buffer drain, so inline-asm assumptions about line size and page size are the main study point.
