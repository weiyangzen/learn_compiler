# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.h`
- Purpose: PRL data structures, entry bitfield definitions, lifecycle helpers, and abort macro.
- Important symbols/configuration: `struct xe_guc_page_reclaim_entry` packs validity, size, and physical address fields into one qword; `struct xe_page_reclaim_list` tracks `entries` and `num_entries`; inline helpers identify new/valid lists and refcount the backing page; `xe_page_reclaim_list_abort()` invalidates, bumps a GT stat, and logs.
- Dependencies/integration/risks: the bitfield layout is ABI-like with GuC-facing meaning; the backing store is page-granular and lifetime is managed via `get_page`/`put_page`.
