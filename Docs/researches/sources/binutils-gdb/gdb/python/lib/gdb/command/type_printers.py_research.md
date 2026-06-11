# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/type_printers.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/type_printers.py`
- Purpose: provides `info/enable/disable type-printer` commands over objfile, progspace, and global type-printer lists.
- Important symbols/config: `InfoTypePrinter` prints enabled state; `_EnableOrDisableCommand` searches by exact printer name, toggles `.enabled`, and implements completion via prefix matching.
- Dependencies/integration/risks: operates on `objfile.type_printers`, `gdb.current_progspace().type_printers`, and `gdb.type_printers`; names are global across all loci for the command surface, so duplicate names can toggle multiple printers and ambiguity is intentional.
