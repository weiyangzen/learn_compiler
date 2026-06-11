# Research: sources/babeltrace/src/ctf-writer/field-wrapper.c

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/field-wrapper.c`
- Purpose: allocates and reuses a tiny wrapper object whose only owned payload is `field`.
- Important symbols: `bt_ctf_field_wrapper_new()` allocates a unique `bt_ctf_object`; `bt_ctf_field_wrapper_destroy()` requires `field == NULL`; `bt_ctf_field_wrapper_create()` acquires a wrapper from `bt_ctf_object_pool`.
- Dependencies and role: uses GLib allocation, `object-pool.h`, `fields.h`, and the local logging layer. This is infrastructure for pooled field ownership rather than field logic itself.
- Risks/study notes: `bt_ctf_field_wrapper_create()` ignores its `ft` parameter and immediately asserts `field_wrapper->field`; that means pooled/new objects must already be populated elsewhere, or this path is inconsistent. The destroy log message says “Putting stream class.”, which looks stale and not wrapper-specific.
