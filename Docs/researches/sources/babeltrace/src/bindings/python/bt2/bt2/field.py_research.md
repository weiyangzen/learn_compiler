# Research: sources/babeltrace/src/bindings/python/bt2/bt2/field.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/field.py`
Purpose: large runtime value layer mapping native field instances to Pythonic scalars, mappings, sequences, options, variants, arrays, and blobs. Important symbols: dispatch helpers `_create_field_from_ptr*()`, `_get_leaf_field()`, base `_FieldConst/_Field`, and the full class family for numeric, string, structure, option, variant, array, and blob fields, with `_TYPE_ID_TO_CONST_OBJ/_TYPE_ID_TO_OBJ` as the central type registry. Dependencies/integration: bound tightly to `native_bt` field accessors/mutators and to `field_class` metadata; owner pointer/ref callbacks are critical for nested field lifetime management. Risks/study notes: equality intentionally compares “leaf” contents for options/variants, mutable fields are made unhashable, range checks are enforced in Python for integers, and several APIs expose structural convenience (`value` setters, mapping/sequence behavior) that hide native preconditions but can raise on type mismatches or unselected variant/empty option states.
