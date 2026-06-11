# Research: sources/bpf-next/include/linux/page-isolation.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page-isolation.h`
- Interface for pageblock isolation used by memory hotplug, CMA, and compaction-style workflows.
- Important symbols/config: isolate-bit helpers, `enum pb_isolate_mode`, `init_pageblock_migratetype()`, `start_isolate_page_range()`, `undo_isolate_page_range()`, `test_pages_isolated()`, and `page_is_unmovable()`. `CONFIG_MEMORY_ISOLATION` controls whether pageblock-isolate bit helpers are real or stubbed.
- Dependencies/integration: sits on top of pageblock migratetype metadata and zone/page structures.
- Risks/study notes: the mode enum changes what counts as acceptable during isolation, especially around `PageHWPoison()` and `PageOffline()`. Stubs simply report false/no-op for per-pageblock isolate state, but the range APIs remain declared and must be implemented elsewhere.
