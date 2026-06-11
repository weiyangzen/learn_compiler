# Research: sources/binutils-gdb/include/gdb/signals.def

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gdb/signals.def`
Purpose: master signal table for GDB’s internal numbering and remote protocol numbering. Important content: `SET(...)` entries mapping enum name, stable numeric value, printable short name, and description for standard Unix signals, realtime ranges, Mach exceptions, internal/default placeholders, and `GDB_SIGNAL_LAST`. Integration role: included multiple times with different `SET` definitions to generate enums, tables, or printers. Risk: numbering is protocol ABI and explicitly must never be renumbered; platform oddities are preserved for compatibility, not cleanliness.
