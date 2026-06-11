# Research: sources/bpf-next/arch/csky/mm/cachev2.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/cachev2.c`
Cache-v2 implementation using dedicated cache instructions when available, otherwise SMP broadcast plus locked control-register loops for icache invalidation. It exports `dcache_wb_line/range`, `cache_wbinv_range`, and DMA sync helpers. Compared with v1 it is simpler and more instruction-driven; risk is SMP visibility when `CONFIG_CPU_HAS_ICACHE_INS` is absent.
