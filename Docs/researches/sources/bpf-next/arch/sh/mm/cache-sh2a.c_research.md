# Research: sources/bpf-next/arch/sh/mm/cache-sh2a.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-sh2a.c`
- Purpose: SH-2A cache maintenance backend with ranged D/I flushes and full-cache thresholds.
- Important symbols: `MAX_OCACHE_PAGES/MAX_ICACHE_PAGES`, `sh2a_flush_oc_line()`, `sh2a_invalidate_line()`, and installed flush hooks.
- Dependencies/integration: uses uncached mode, direct array access, and optional writeback handling.
- Risks/study notes: large ranges fall back to whole-cache operations; D-cache and I-cache thresholds are separate and tuned constants.
