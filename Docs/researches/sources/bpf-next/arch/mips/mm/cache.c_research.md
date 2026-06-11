# Research: sources/bpf-next/arch/mips/mm/cache.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/cache.c`
- Purpose: central cache-operation dispatch table, cacheflush syscall, dcache/icache interaction helpers, and protection-map setup.
- Important symbols: global function pointers like `flush_cache_page`, `flush_icache_range`, `flush_data_cache_page`; `SYSCALL_DEFINE3(cacheflush)`; `__flush_dcache_folio_pages()`, `__update_cache()`, `cpu_cache_init()`.
- Dependencies/integration: backend-specific init in `r3k_cache_init()`, `r4k_cache_init()`, or `octeon_cache_init()` fills the function pointers. VM and filesystem paths call the exported helpers.
- Risks: many operations become indirect calls; backend init must happen correctly before use. `cacheflush` syscall ignores the `cache` selector and always flushes user icache range.
- Study notes: this file is the abstraction boundary between generic MM/users and CPU-specific cache logic.
