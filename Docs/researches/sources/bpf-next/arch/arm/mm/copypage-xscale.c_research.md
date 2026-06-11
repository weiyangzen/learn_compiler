# Research: sources/bpf-next/arch/arm/mm/copypage-xscale.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/copypage-xscale.c`
Purpose: original XScale minicache-based copy/clear implementation that remaps the source through `COPYPAGE_MINICACHE` to avoid polluting the main D-cache. Important symbols/config: `minicache_pgprot`, `minicache_lock`, `mc_copy_user_page()`, `xscale_mc_copy_user_highpage()`, `xscale_mc_clear_user_highpage()`, `xscale_mc_user_fns`; it flushes dirty source aliases via `PG_dcache_clean` bookkeeping before temporary remap. Integration/risk/study notes: same scratch-mapping pattern as `v4mc`, but XScale-specific assembly adds prefetching and separate clean/invalidate operations; correctness hinges on the lock-protected temporary mapping and on cache-line operations matching this core family.
