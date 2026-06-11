# Research: sources/bpf-next/arch/arm/mm/cache-v7.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v7.S`
Primary ARMv7-A cache backend providing L1 invalidation for secondary bring-up, full D-cache set/way flushes across levels, I-cache invalidation, coherent range handling, DMA maintenance, and optional big.LITTLE icache-line workaround support. Important symbols are `v7_invalidate_l1`, `v7_flush_dcache_all`, `v7_flush_kern_cache_louis`, `v7_coherent_user_range`, `icache_size` under `CONFIG_CPU_ICACHE_MISMATCH_WORKAROUND`, and multiple ARM errata gates (`643719`, `764369`, `775420`, `814220`). It integrates as the modern `CPU_CACHE_V7` backend and is also wrapped by B15 RAC logic for whole-cache operations. Risks/study notes: this file is highly SMP- and errata-sensitive; LoUIS/LoC handling, cache geometry reads, and inner-shareable barriers are central to correctness on multicore systems.
