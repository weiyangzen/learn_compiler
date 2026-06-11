# Research: sources/bpf-next/mm/kasan/report_hw_tags.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/report_hw_tags.c`
- Purpose: hardware tag-based KASAN reporting primitives for first-bad-address resolution, alloc-size inference, metadata row fetch, and tag printing.
- Important symbols/config: `kasan_find_first_bad_addr()` returns the reset-tag access address directly; `kasan_get_alloc_size()` walks hardware memory tags; `kasan_print_tags()` prints pointer vs memory tag.
- Dependencies: hardware tag accessors like `hw_get_mem_tag()`, shared report constants such as `KASAN_TAG_INVALID`, `META_BYTES_PER_ROW`.
- Integration role: plugs into common `report.c` through the mode hook API; keeps generic shadow assumptions out of MTE/hardware-tag mode.
- Risks: alloc-size inference stops at first invalid tag and returns `0` for freed objects, so higher layers must fall back to cache object size. No bug-type classification logic lives here.
- Study notes: unlike generic/sw-tags, metadata rows are synthesized by sampling memory tags per granule, not by copying a contiguous shadow region.
