# Research: sources/bpf-next/mm/debug_page_alloc.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/debug_page_alloc.c`
- Purpose: early boot controls for page-allocation debugging and guard pages.
- Important symbols/config: `_debug_pagealloc_enabled_early`, static keys `_debug_pagealloc_enabled` and `_debug_guardpage_enabled`, early params `debug_pagealloc` and `debug_guardpage_minorder`, and helpers `__set_page_guard()` / `__clear_page_guard()`.
- Dependencies: page allocator types/macros, early parameter parsing, page isolation helpers.
- Integration role: hooks allocator behavior at low level by marking small-order buddy pages as guard pages when configured.
- Risks: guard pages are only set below `debug_guardpage_minorder()`; invalid boot values are rejected but only log and continue.
- Study notes: this file is mostly policy toggles and state plumbing; the actual runtime behavior is concentrated in the two guard-page helpers.
