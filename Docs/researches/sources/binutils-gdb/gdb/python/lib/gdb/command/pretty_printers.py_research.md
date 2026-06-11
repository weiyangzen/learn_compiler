# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/pretty_printers.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/pretty_printers.py`
- Purpose: implements `info/enable/disable pretty-printer`, covering global, current progspace, and objfile printer registries, including subprinters.
- Important symbols/config: `parse_printer_regexps` parses `OBJECT-REGEXP` plus `printer;subprinter`; `InfoPrettyPrinter` sorts printers by name for stable display; `do_enable_pretty_printer_1` preserves subprinter state when toggling a collection printer.
- Dependencies/integration/risks: uses `gdb.pretty_printers`, `progspace.pretty_printers`, `objfile.pretty_printers`, `gdb.Style`; counts subprinters individually for summaries, but enable/disable semantics are subtle when a printer has subprinters and only some are toggled, and function-style legacy printers may lack `enabled`/`name`.
