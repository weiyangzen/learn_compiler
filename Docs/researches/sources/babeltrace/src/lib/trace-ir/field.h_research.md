# Research: sources/babeltrace/src/lib/trace-ir/field.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field.h`
- Declares the runtime field hierarchy: base `bt_field`, per-type storage structs, and the small vtable used for dev-mode reset/frozen/is-set operations.
- Key state is `class`, `parent`, `index_in_array`, `is_set`, and `frozen`; structure fields additionally track scope-root ownership back to an event or packet.
- Dev-mode macros gate important semantics: in non-dev builds, `bt_field_is_set`, `bt_field_reset`, and `bt_field_set_single` become no-ops/defaults, so correctness checks are largely debug-time only.
- Study note: the split between schema (`field_class`) and runtime value container (`field`) is clean; array/structure/variant parentage mirrors the schema tree for traversal and diagnostics.
