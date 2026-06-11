# Research: sources/bpf-next/mm/kasan/report_sw_tags.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/report_sw_tags.c`
- Purpose: software tag-based KASAN reporting helpers for tag mismatch localization, alloc-size inference, metadata row fetch, and minimal stack ownership reporting.
- Important symbols/config: `kasan_find_first_bad_addr()` walks granules until shadow tag differs from pointer tag; `kasan_get_alloc_size()` treats `KASAN_TAG_INVALID` as end-of-object/freed marker.
- Dependencies: tag helpers `get_tag()`, `kasan_reset_tag()`, `kasan_mem_to_shadow()`, slab metadata, optional `CONFIG_KASAN_STACK`.
- Integration role: mode backend for common report code; exposes `kasan_print_tags()` and a reduced `kasan_print_address_stack_frame()` compared with generic mode.
- Risks: stack reporting is intentionally shallow in this mode, so diagnosis is less rich than generic KASAN. Freed-object size inference has the same zero/fallback pattern as other modes.
- Study notes: this file is small because more complex tag-mode classification happens in `report_tags.c`, not here.
