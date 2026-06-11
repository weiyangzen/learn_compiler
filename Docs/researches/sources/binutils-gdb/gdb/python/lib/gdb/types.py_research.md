# Research: sources/binutils-gdb/gdb/python/lib/gdb/types.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/types.py`
- Purpose: utilities for GDB `Type` handling plus registration/execution of type printers.
- Important symbols/config: `get_basic_type` strips refs/rvalue refs/typedefs/qualifiers; `has_field` recursively checks base classes; `make_enum_dict` extracts enum constants; `deep_items` recursively traverses anonymous fields; `TypePrinter` is the expected interface and `get_type_recognizers` assembles enabled recognizers in objfile→progspace→global order.
- Dependencies/integration/risks: integrates with `gdb.type_printers` and `ptype`-style type recognition; `register_type_printer` does no deduplication/validation beyond choosing global vs local locus.
