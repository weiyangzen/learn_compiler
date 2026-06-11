# Research: sources/babeltrace/src/lib/value.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/value.c`
Central dynamic value-object implementation: singleton null, bool/integer/real/string/array/map creation, deep copy, deep equality, recursive freeze, array/map mutation, map extension, traversal, and ref helpers. It depends heavily on GLib containers (`GString`, `GPtrArray`, `GHashTable`) and the common refcount/assert/error infrastructure; arrays/maps own contained values via registered destroy callbacks, and freezing propagates recursively into nested containers. Risks/notes: `bt_value_bool_set()` lacks the hot/frozen precondition present on other mutators; `bt_value_integer` access relies on a confusing signed/unsigned union field naming defined in the header; map extension is replace-by-deep-copy, not structural merge.
