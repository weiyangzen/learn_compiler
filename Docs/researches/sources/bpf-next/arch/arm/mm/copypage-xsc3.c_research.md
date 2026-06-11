# Research: sources/bpf-next/arch/arm/mm/copypage-xsc3.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/copypage-xsc3.c`
Purpose: 3rd-generation XScale optimized user-page copy/clear without the old minicache trick, using XScale doubleword loads/stores and D-line invalidates. Important symbols/config: `xsc3_mc_copy_user_page()`, `xsc3_mc_copy_user_highpage()`, `xsc3_mc_clear_user_highpage()`, `xsc3_mc_user_fns`; the copy path does a `flush_cache_page()` on the source before the assembly loop. Integration/risk/study notes: CPU-specific hook table integration mirrors other `copypage-*` files; the inline `.arch xscale` assembly and loop trip count `PAGE_SIZE / 64 - 1` are the details most worth checking for instruction-set and cache-line assumptions.
