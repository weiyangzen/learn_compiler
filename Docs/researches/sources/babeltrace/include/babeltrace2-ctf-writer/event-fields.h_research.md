# Research: sources/babeltrace/include/babeltrace2-ctf-writer/event-fields.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/event-fields.h`
Purpose: backward-compatibility shim for field refcount operations in the pre-2.0 CTF writer API. Important symbols: inline `bt_ctf_field_get()` and `bt_ctf_field_put()` forwarding to `bt_ctf_object_get_ref()`/`put_ref()`. Dependencies: `object.h`, `field-types.h`, and `fields.h`. Integration role: preserves older call sites without redefining field semantics. Risks/study notes: header adds no new behavior; it exists mainly to stabilize source compatibility.
