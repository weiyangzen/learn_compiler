# Research: sources/bpf-next/arch/sh/mm/cache-sh4.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-sh4.c`
- Purpose: main SH-4 cache backend, handling aliasing, page/range flushes, icache invalidation, and per-page coherency work.
- Important symbols: `sh4_flush_icache_range`, `sh4_flush_dcache_folio`, `sh4_flush_cache_mm/page/range`, `flush_cache_one()`, `__flush_cache_one()`, `flush_dcache_all()`, `flush_icache_all()`, `sh4_cache_init()`.
- Dependencies/integration: depends on cache geometry, `kmap_coherent`/`kmap_atomic`, folio flags like `PG_dcache_clean`, and low-level cache instructions from `asm/cache_insns.h`.
- Risks/study notes: alias handling is central; `flush_cache_page()` conditionally uses coherent mappings for foreign ASIDs; uncached execution is required for some cache-array operations.
