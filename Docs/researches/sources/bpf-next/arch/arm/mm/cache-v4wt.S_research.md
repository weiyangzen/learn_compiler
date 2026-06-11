# Research: sources/bpf-next/arch/arm/mm/cache-v4wt.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v4wt.S`
ARMv4 write-through backend implementing invalidate-oriented cache maintenance with no write-buffer assumptions. Important symbols are `CACHE_DSEGMENTS`, `CACHE_DENTRIES`, `CACHE_DLIMIT`, and the `v4wt_*` routines, especially `v4wt_dma_inv_range` and `v4wt_flush_user_cache_range`. It integrates as `CPU_CACHE_V4WT` for ARM920/922/925-like setups chosen in Kconfig. Study note: the code assumes write-through behavior, so it is simpler than write-back backends and should not be generalized across cache policy variants.
