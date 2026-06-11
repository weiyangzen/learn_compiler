# Research: sources/bpf-next/drivers/md/dm-vdo/int-map.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/int-map.h`
- Purpose: opaque API for `u64 -> void *` maps.
- Important symbols/config:
  - Exposes create/free/size/get/put/remove.
  - Documents that insert can trigger growth, but table never shrinks.
- Dependencies/integration:
  - Minimal header, used broadly across the dm-vdo code shown.
- Risks:
  - API contract forbids `NULL` values, which is essential because lookup failure also returns `NULL`.
- Study notes:
  - `put()` supports “update existing or insert” semantics via `update` and optional `old_value_ptr`.
