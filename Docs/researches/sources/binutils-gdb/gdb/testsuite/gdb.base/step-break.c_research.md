# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-break.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-break.c`
Purpose: stepping in the presence of loop breakpoints. `main` loops forever while volatile `i > 0`, incrementing `i` twice on marked lines. Study note: infinite growth keeps the loop alive so GDB can test step/continue interactions around breakpoints inside loops.
