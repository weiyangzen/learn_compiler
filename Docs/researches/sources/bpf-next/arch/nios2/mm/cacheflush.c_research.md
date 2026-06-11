# Research: sources/bpf-next/arch/nios2/mm/cacheflush.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/mm/cacheflush.c`
Purpose: data/instruction cache maintenance implementation. Important functions are internal `__flush_*`/`__invalidate_dcache`, public `flush_cache_*`, `flush_icache_range`, `flush_dcache_range`, folio/page helpers, `update_mmu_cache_range()`, and user-page copy/clear routines; it depends on runtime `cpuinfo`, folio APIs, and TLB reload. Integration role: coherence layer for exec mappings, aliases, DMA-adjacent paths, and page faults; risks: several paths bound flush span by cache size, and alias handling is limited to current `active_mm`/shared mappings.
