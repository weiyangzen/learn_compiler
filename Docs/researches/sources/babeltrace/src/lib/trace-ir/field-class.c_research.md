# Research: sources/babeltrace/src/lib/trace-ir/field-class.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-class.c`
- Core implementation for trace IR schema objects: constructors/destructors and mutators for bit arrays, booleans, integers, enumerations, reals, structures, options, variants, arrays, strings, and BLOBs, plus user-attributes and freezing.
- Important patterns: `init_field_class()`, `append_named_field_class_to_container_field_class()`, `bt_field_class_struct_mark_scope_root()`, and `bt_resolve_field_paths()` integration for selector/length references. MIP version gates are pervasive: MIP 0 uses `bt_field_path` references, MIP >= 1 uses `bt_field_location`.
- Dependencies are broad: object/refcount framework, value maps, integer range sets, trace classes, field paths/locations, and common assertion/status helpers. Integration role is central: stream/event classes attach structure FCs here, while runtime `field.c` instantiates value objects from these schemas.
- Risks/study notes: `size_is_valid_for_enumeration_field_class()` is a TODO that always returns true, so shrinking an enum-backed integer range may not validate existing mappings; `set_named_field_class_user_attributes()` duplicates the non-null assert and does not visibly enforce “map value” like top-level FC setters do; several temporary label buffers (`label_buf`) are reused mutable scratch state, so callers should treat returned label arrays as ephemeral.
