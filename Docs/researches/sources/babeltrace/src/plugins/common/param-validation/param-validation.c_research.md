# Research: sources/babeltrace/src/plugins/common/param-validation/param-validation.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/plugins/common/param-validation/param-validation.c`
Implements recursive parameter validation against descriptor trees: type checking, map-key allowlists/required entries, array length bounds plus element validation, string choice validation, custom validation callbacks, and scoped error-path construction. It uses a scope stack (`foo.bar[2]`) to produce targeted error messages and builds on `bt_value_map_foreach_entry_const()` for map traversal. Integration/risk notes: unknown keys are hard errors, missing mandatory keys are detected after traversal, and callers must free the returned `gchar *error`.
