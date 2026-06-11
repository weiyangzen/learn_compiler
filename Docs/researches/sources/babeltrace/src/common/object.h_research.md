# Research: sources/babeltrace/src/common/object.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/object.h`
- Purpose: inline reference-counting and parent-ownership framework built around `struct bt_object`.
- Important symbols/configuration: initialization helpers (`bt_object_init_*`), ref helpers (`bt_object_get_ref*`, `bt_object_put_ref*`), parent management (`bt_object_set_parent`, `bt_object_get_parent`), parent-aware release path (`bt_object_with_parent_release_func`), and convenience macros `BT_OBJECT_PUT_REF_AND_RESET`/`BT_OBJECT_MOVE_REF`.
- Dependencies/integration: depends on `common/assert.h`, `object-struct.h`, and optionally logging through `BT_LOGT` if defined by includers; forms the ownership model for many internal objects.
- Risks: all logic assumes shared objects have valid release callbacks; parented objects can be in a zero-ref state while still parent-owned, so resurrection/ref-transfer paths are delicate; not thread-safe.
- Study notes: `bt_object_get_ref_no_null_check()` increments the parent when reviving a zero-ref child with a parent, which is the key nuance of this ownership scheme.
