# Research: sources/babeltrace/include/babeltrace2/trace-ir/field-location.h

Source group: `group-000005-0aaab7e2bb78`
Grouped report: `Docs/researches/groups/group-000005-0aaab7e2bb78_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/field-location.h`

Purpose: MIP 1 field-link descriptor API. A `bt_field_location` names a path from a root scope to a target field using structure member names, enabling linked dynamic BLOB/array lengths and option/variant selectors in newer graphs.

Important symbols/configuration:
- `bt_field_location_scope` defines the four legal roots: packet context, event common context, event specific context, and event payload.
- `bt_field_location_create()` copies a root scope plus a non-empty array of string items.
- Introspection APIs are minimal: `bt_field_location_get_root_scope()`, `bt_field_location_get_item_count()`, `bt_field_location_get_item_by_index()`.
- Shared-object lifetime follows the standard Babeltrace pattern with `get_ref`, `put_ref`, and move/reset macros.
- The documented traversal algorithm is semantic, not just structural: items name structure members, but resolution may step through arrays, options, or variants based on the runtime current field.

Dependencies:
- No local includes beyond the umbrella guard and `extern "C"` boilerplate; relies on opaque declarations from the umbrella headers.
- The docs reference many field runtime accessors (`bt_field_structure_borrow_member_field_by_name_const()`, array/option/variant borrow APIs), showing that this type is consumed by runtime field navigation and by field-class link metadata.

Integration role:
- This is the MIP 1 replacement for `bt_field_path`. The key upgrade is member-name addressing instead of index-based addressing, which supports ambiguous/branching layouts better, especially through variants.
- Field-class APIs in `field-class.h` store and expose these locations for linked dynamic BLOBs/arrays and selector-driven option/variant classes.

Risks:
- MIP-gated: only valid for trace classes created in graphs with effective MIP 1.
- The item list must be interpreted against runtime field shape; a stale or mismatched location could fail logically even if the object itself is well-formed.
- Since items are strings, schema renames are ABI-significant for any producer/consumer code that constructs locations manually.

Study notes:
- Compared with `bt_field_path`, this API shifts from positional addressing to symbolic addressing. That is the main architectural change.
- The traversal description is worth studying alongside linked-field rules in `field-class.h`; together they define how selector/length indirections work under MIP 1.
