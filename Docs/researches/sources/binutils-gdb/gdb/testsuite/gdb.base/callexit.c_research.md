# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/callexit.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/callexit.c`
Purpose: support program for testing inferior function calls that terminate the process. `callexit()` simply calls `exit(0)`, so the debugger must cope with the inferior disappearing mid hand-call.
