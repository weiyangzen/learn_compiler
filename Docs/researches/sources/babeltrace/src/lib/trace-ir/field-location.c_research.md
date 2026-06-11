# Research: sources/babeltrace/src/lib/trace-ir/field-location.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-location.c`
- Implements `bt_field_location`, the MIP >= 1 representation of a field reference as `(root scope, string item path)`.
- `bt_field_location_create()` enforces `trace_class` MIP >= 1 and `item_count >= 1`, allocates a refcounted object, and duplicates each item string into a `GPtrArray`; getters expose root scope and indexed items.
- Dependencies are light: object model, assertions, GLib arrays/strings, and the corresponding header. Integration is with modern option/variant/dynamic-array/blob field classes that store `const bt_field_location *`.
- Risk/study note: creation does not visibly validate individual `items[i]` values before `g_strdup()`, so null/invalid item components are not screened here.
