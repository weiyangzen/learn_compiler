# Research: sources/bpf-next/arch/sh/mm/cache-sh2.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-sh2.c`
- Purpose: SH-2 cache maintenance backend.
- Important symbols: `sh2__flush_wback_region`, `sh2__flush_purge_region`, `sh2__flush_invalidate_region`; `sh2_cache_init()` wires global function pointers.
- Dependencies/integration: uses cache address array/tag matching and CCR invalidate for writeback-cache builds.
- Risks/study notes: writeback invalidation falls back to global invalidate because SH-2 lacks per-line invalidation; correctness depends on tag compare against physical-address mask.
