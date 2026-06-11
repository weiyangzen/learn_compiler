# Research: sources/babeltrace/include/babeltrace2-ctf-writer/fields.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/fields.h`
Purpose: legacy runtime field-value API. Important symbols: `bt_ctf_field_create()`, `bt_ctf_field_copy()`, type queries, signed/unsigned integer accessors, floating-point/string accessors, structure/array/sequence/variant traversal, and sequence-length/variant-selection operations. Dependencies: forward declarations of events, event classes, and field types; relies on `enum bt_ctf_field_type_id` from `field-types.h` even though it is not directly included here in the visible snippet. Integration role: runtime counterpart to `field-types.h`, used to populate event payloads, contexts, headers, and packet metadata. Risks/study notes: one inline compatibility helper appears inverted by name and behavior: `bt_ctf_field_signed_integer_set_value()` calls `bt_ctf_field_integer_signed_get_value()`, which looks suspicious and worth verifying in the broader codebase.
