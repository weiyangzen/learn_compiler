# Research: sources/bpf-next/arch/sh/mm/cache.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache.c`
- Purpose: common cache API glue, per-CPU dispatch, alias accounting, and high-level copy/flush helpers.
- Important symbols: function-pointer hooks `local_flush_*` and `__flush_*`; `cacheop_on_each_cpu()`; user-page copy helpers; `cpu_cache_init()` chooses backend and computes alias masks.
- Dependencies/integration: central integration point for all cache backends, MM page-copy helpers, coherent kmap, SMP flush dispatch, and folio alias tracking.
- Risks/study notes: SHX3 cross-core IPI flushing is conditional; alias-clean bit handling (`PG_dcache_clean`) is subtle and shared across copy/update paths; disabled-cache case leaves no-op hooks installed.
