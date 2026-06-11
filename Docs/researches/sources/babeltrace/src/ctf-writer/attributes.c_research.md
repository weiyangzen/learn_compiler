# Research: sources/babeltrace/src/ctf-writer/attributes.c

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/ctf-writer/attributes.c`
- Purpose: implements a small attribute container for the CTF writer, modeled as an array of `[name, value]` pairs using the private value-object API.
- Important symbols: `bt_ctf_attributes_create/destroy`, `bt_ctf_attributes_get_count`, `bt_ctf_attributes_get_field_name`, `bt_ctf_attributes_borrow_field_value`, `bt_ctf_attributes_set_field_value`, `bt_ctf_attributes_borrow_field_value_by_name`, `bt_ctf_attributes_freeze`; internal constants `BT_CTF_ATTR_NAME_INDEX` and `BT_CTF_ATTR_VALUE_INDEX`.
- Dependencies/integration: built on `bt_ctf_private_value_*` array/string/value helpers, `bt_ctf_object_put_ref`, and `bt_ctf_value_freeze`; integrates with CTF metadata/value handling rather than using a bespoke map structure.
- Integration role: provides mutable name/value metadata storage for writer-side attributes such as trace or stream metadata fields.
- Risks: lookup by name is O(n); structural invariant is implicit, not enforced globally; most accessors return borrowed pointers whose lifetime depends on the parent value object; `freeze()` freezes only contained values, not the outer array, so attribute membership can still change later by design.
- Study notes: the JSON-like comment at creation time captures the real data model. The main internal helper is `bt_ctf_attributes_borrow_field_by_name()`, which scans the array and returns the pair object rather than the value directly.
