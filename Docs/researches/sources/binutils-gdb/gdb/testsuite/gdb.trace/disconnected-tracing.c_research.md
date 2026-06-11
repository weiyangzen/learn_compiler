# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/disconnected-tracing.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/disconnected-tracing.c`
Purpose: tiny target for disconnected tracing state and simple struct/global collection. Important symbols: `start`, `end`, global `struct foo foo`. Dependencies/role: minimal call sequence `start(); end();` gives the harness easy trace boundaries. Risks/study notes: almost all semantics come from the tracing mode, not the inferior.
