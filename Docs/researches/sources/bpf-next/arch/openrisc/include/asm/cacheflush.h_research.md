# Research: sources/bpf-next/arch/openrisc/include/asm/cacheflush.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/cacheflush.h`
Purpose: cache maintenance API declarations and generic integration. It declares local flush/invalidate helpers, SMP icache broadcast behavior, convenience block macros, `sync_icache_dcache()`, `PG_dc_clean`, and minimal `flush_dcache_folio/page` semantics before including generic cacheflush support. Integration role: contract for MM, exec, and DMA/cache coherence; study note: dirty/clean tracking is page-flag based rather than eager flushing.
