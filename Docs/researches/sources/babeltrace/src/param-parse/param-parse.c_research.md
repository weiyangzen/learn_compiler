# Research: sources/babeltrace/src/param-parse/param-parse.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/param-parse/param-parse.c`
Implements a GLib `GScanner`-based parser for a top-level INI-like `key=value,key2=value2` parameter string with nested arrays (`[...]`) and maps (`{...}`). Values can be signed integers, explicit unsigned integers with `+`, floats, double-quoted strings, booleans/null via identifiers, or nested containers; results are built as `bt_value` maps/arrays. Risks/notes: duplicate map keys are silently overwritten through `bt_value_map_insert_entry()` semantics; the parser only accepts double-quoted strings and unquoted map keys matching the configured identifier grammar.
