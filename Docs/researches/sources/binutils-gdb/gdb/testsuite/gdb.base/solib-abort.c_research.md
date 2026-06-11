# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort.c`
Purpose: main executable for shared-library abort tests. `main` simply calls external `callee()` then would return `0`; in practice `abort()` in the DSO should prevent normal return. Study note: crisp separation of caller and crashing callee aids backtrace checks.
