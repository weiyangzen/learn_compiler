# Research: sources/bpf-next/arch/arm/include/asm/cacheflush.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/cacheflush.h`
Purpose: main ARM cache maintenance interface. Important pieces are `struct cpu_cache_fns`, `MULTI_CACHE` indirection, `__flush_icache_all()` selection logic, VIVT/VIPT-sensitive `flush_cache_*` helpers, DMA/cache sync helpers, `v7_exit_coherency_flush()`, and dcache/icache coherence APIs for user/kernel execution. Depends heavily on `glue-cache.h`, cache type detection, outer cache support, barriers, MM types, and CPU-specific assembly implementations. Risks/study: semantics are cache-topology-dependent; aliasing/VIVT cases require stronger flushing, and several helpers are explicitly private to DMA or mapping subsystems.
