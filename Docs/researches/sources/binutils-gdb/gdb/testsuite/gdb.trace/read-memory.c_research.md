# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/read-memory.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/read-memory.c`
Purpose: tests reading collected vs non-collected memory values around tracepoints. Important symbols: `testglob`, `testglob_not_collected`, `constglob`, `constglob_not_collected`, `start`, `end`. Dependencies/role: increments selected globals before and during the traced interval so the harness can distinguish sampled memory classes. Risks/study notes: no synchronization or complex control flow.
