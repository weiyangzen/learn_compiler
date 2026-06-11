# Research: sources/bpf-next/arch/arm/mm/dma.h

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/dma.h`
Purpose: arch-private abstraction layer for cache maintenance used by DMA code. Important symbols/config: `dmac_map_area` and `dmac_unmap_area`, either compile-time glued to single-cache implementations via `__glue(_CACHE, ...)` when `!MULTI_CACHE`, or indirected through `cpu_cache` function pointers when `MULTI_CACHE` is enabled. Integration/risk/study notes: tiny header, but it defines the contract the DMA code relies on for CPU/device visibility; main study point is that these hooks are explicitly private to DMA and should not be used as general cacheflush APIs.
