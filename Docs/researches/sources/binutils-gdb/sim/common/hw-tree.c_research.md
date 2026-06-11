# Research: sources/binutils-gdb/sim/common/hw-tree.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-tree.c`
- Purpose: parses the textual device-tree DSL, creates devices on demand, attaches properties and interrupt edges, and supports traversal/printing/lookups.
- Important symbols: `name_specifier`, split/parse helpers (`split_device_specifier`, `split_find_device`, `parse_reg_property`, `parse_ranges_property`, `parse_integer_property`, `parse_string_property`), top-level APIs `hw_tree_create`, `hw_tree_parse`, `hw_tree_finish`, `hw_tree_print`, and `hw_tree_find_*`.
- Dependencies/integration: drives `hw_create`/`hw_finish`, property setters, and `hw_port_attach`; this is the entry point behind `-o`-style simulator configuration examples in device comments.
- Risks/study notes: parsing is buffer-based and uses fixed-size arrays plus `vsprintf`, so malformed or very large inputs can overflow/abort; alias expansion comes from `/aliases`; interrupt syntax uses `>` followed by source port, destination port, and destination path.
