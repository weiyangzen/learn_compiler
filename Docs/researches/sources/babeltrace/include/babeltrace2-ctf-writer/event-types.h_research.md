# Research: sources/babeltrace/include/babeltrace2-ctf-writer/event-types.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/event-types.h`
Purpose: backward-compatibility shim for field-type refcount operations. Important symbols: inline `bt_ctf_field_type_get()` and `bt_ctf_field_type_put()`. Dependencies: `object.h` and `field-types.h`. Integration role: same compatibility layer pattern as `event-fields.h`, but for schema/type objects. Risks/study notes: trivial wrapper header; real semantics live in the object system and field-type implementation.
