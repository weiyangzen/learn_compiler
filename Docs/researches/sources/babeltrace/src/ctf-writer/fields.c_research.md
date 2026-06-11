# Research: sources/babeltrace/src/ctf-writer/fields.c

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/fields.c`
- Purpose: concrete CTF writer field implementation: creation, recursive initialization of compound fields, value access/mutation, validation/reset/freeze traversal, and binary serialization through `ctfser`.
- Important symbols: per-kind method tables (`bt_ctf_field_*_methods`), `field_create_funcs[]` dispatch by `BT_CTF_FIELD_TYPE_ID_*`, `bt_ctf_field_create()`, `bt_ctf_field_serialize_recursive()`, and serializers like `bt_ctf_field_integer_serialize()` and `bt_ctf_field_structure_serialize_recursive()`.
- Dependencies and role: depends on `fields.h`/`field-types.h`, `ctfser`, endian helpers, GLib containers, and object refcounting. This is the runtime counterpart to `field-types.h`: types describe layout, this file instantiates and writes payloads.
- Risks/study notes: `bt_ctf_field_variant_is_set_recursive()` returns early when the tag is set, without requiring the current payload field to be set, so “is set” can be overstated. `bt_ctf_field_variant_create()` does not check the return value of `bt_ctf_field_common_variant_initialize()`. Struct/array reset comments mention lazy allocation, but creation here eagerly allocates members for those kinds.
