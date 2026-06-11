# Research: sources/bpf-next/arch/openrisc/mm/cache.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/mm/cache.c`
- Purpose: local cache maintenance helpers and icache/dcache synchronization on executable mappings.
- Important symbols: `cpu_cache_is_present`, `local_*cache_*`, `update_cache`.
- Dependencies/integration: uses SPR cache ops, generic page/folio APIs, TLB/cacheflush glue.
- Risks/study notes: `update_cache()` marks folio clean with `PG_dc_clean` and syncs only executable mappings because icache is non-snooping. Correctness depends on page-flag discipline elsewhere.
