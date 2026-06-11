# Research: sources/bpf-next/arch/arm/mm/copypage-v6.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/copypage-v6.c`
Purpose: ARMv6 user-page copy/clear support with separate non-aliasing fast paths and aliasing-safe remap paths. Important symbols/config: `v6_copy_user_highpage_nonaliasing()`, `v6_copy_user_highpage_aliasing()`, `discard_old_kernel_data()`, `CACHE_COLOUR(vaddr)`, scratch aliases `COPYPAGE_V6_FROM/TO`, global `v6_lock`, and late boot switch in `v6_userpage_init()` when `cache_is_vipt_aliasing()`. Integration/risk/study notes: integrates generic `copy_page`/`clear_page` with alias-management remaps; comments explicitly call out `FIXME: not highmem safe`, which is the biggest visible limitation and likely the first thing to remember when studying legacy ARMv6 cache-coloring support.
