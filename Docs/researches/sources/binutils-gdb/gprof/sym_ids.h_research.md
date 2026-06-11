# Research: sources/binutils-gdb/gprof/sym_ids.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/sym_ids.h`
Purpose: declares symbol/arc filter table IDs and APIs.

Important symbols: `Table_Id` enum for include/exclude tables across graph/flat/time/annotation/exec output, global `syms`, and parsing/query functions.

Dependencies/integration: shared by `gprof.c`, `hist.c`, and call-graph code.

Risks/study notes: table semantics are positional; callers must use the right enum slot.
