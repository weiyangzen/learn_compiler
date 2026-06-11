# Research: sources/bpf-next/arch/arm/mm/cache-v4.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v4.S`
Generic ARMv4 cache backend with mostly whole-cache invalidation/flush semantics and minimal coherency support, optionally using CP15 if present. Important symbols are `v4_flush_kern_cache_all`, `v4_dma_flush_range`, and the aliasing of user-cache flush to kernel-cache flush. It integrates as the `CPU_CACHE_V4` backend for simple legacy cores. Study note: many operations are intentionally blunt whole-cache actions, reflecting limited architectural cache granularity.
