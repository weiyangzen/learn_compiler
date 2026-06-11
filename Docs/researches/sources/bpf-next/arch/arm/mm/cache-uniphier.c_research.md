# Research: sources/bpf-next/arch/arm/mm/cache-uniphier.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-uniphier.c`
Outer-cache driver for Socionext UniPhier system caches, supporting multi-level cache hierarchy discovery from DT and queued cache maintenance operations without a software spinlock. Important symbols are `struct uniphier_cache_data`, the global `uniphier_cache_list`, queue-operation helpers (`__uniphier_cache_maint_common`, `_range`, `_all`), and DT validation of `cache-level`, `cache-unified`, `cache-line-size`, `cache-sets`, and `cache-size`. It integrates by registering `outer_cache` hooks and enabling all discovered levels from L2 upward. Risks/study notes: the driver relies on hardware arbitration guarantees for atomic queue registration; the local-IRQ disabling around queue submission is therefore a key design assumption.
