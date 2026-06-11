# Research: sources/babeltrace/src/lib/trace-ir/field.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field.c`
- Runtime field-object factory and accessor layer. `bt_field_create()` dispatches on `bt_field_class_type`; per-type helpers allocate nested child fields for structures, arrays, options, and variants, and mutable storage for strings/BLOBs.
- Important symbols are the per-type `bt_field_methods` vtables, `bt_field_destroy()`, scalar setters/getters, dynamic array/blob resizing, structure/array/member borrowing, option selection, and variant selection APIs.
- Dependencies are the schema definitions in `field-class.h`, utility range checks, and the object/assert framework. Integration role: event and packet creation use this file to materialize actual data containers from field classes.
- Risks/study notes: `create_fields_from_named_field_classes()` logs `named_fc->name->str` on field-creation failure, but variant option names are documented as optional for MIP > 0, so that error path can dereference `NULL`; `bt_field_blob_get_data()` marks the field as set before caller writes bytes; dynamic array/blob objects grow backing storage but keep previously allocated child/data memory when logical length shrinks.
