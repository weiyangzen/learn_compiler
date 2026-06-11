# Research: sources/babeltrace/src/lib/trace-ir/field-class.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-class.h`
- Declares the full internal schema graph: base `bt_field_class`, named container helpers, structure/array/option/variant/blob specializations, selector/length cross-reference storage, and scope-root back-pointers.
- Key configuration fields are `type`, `frozen`, `user_attributes`, `parent`, `index_in_parent`, `mip_version`, and weak `trace_class`; many higher-level invariants in `field-class.c` depend on these fields being kept consistent.
- Integration role: this is the internal ABI boundary between schema definition (`field-class.c`), runtime field instantiation (`field.c`), and cross-reference resolution (`resolve-field-path.c`).
- Study note: the header makes MIP transition explicit by supporting both path-based and location-based references in arrays/options/variants; the mixed ownership model (owned refs, weak back-pointers, parent/index metadata) is central to reasoning about teardown and validation.
