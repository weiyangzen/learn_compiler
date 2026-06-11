# Research: sources/bpf-next/arch/sh/mm/cache-sh7705.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-sh7705.c`
- Purpose: specialized cache backend for SH7705 parts with 32KB synonym-prone cache.
- Important symbols: `cache_wback_all()`, `__flush_dcache_page()`, installed hooks for icache range, dcache folio, cache page/all/range, and icache folio.
- Dependencies/integration: selected when SH3 family plus `CPU_SH7705` and 512 dcache sets.
- Risks/study notes: scans whole cache for matching physical page when invalidating aliases; comments note odd user-visible failures without extra icache flush support.
