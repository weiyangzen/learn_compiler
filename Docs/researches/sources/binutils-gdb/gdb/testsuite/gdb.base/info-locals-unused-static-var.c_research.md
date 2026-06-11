# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/info-locals-unused-static-var.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/info-locals-unused-static-var.c`
Contains `main` with a local `static int b = 2;` never used. Integration role is testing whether `info locals` exposes unused function-local statics; risk is only optimization-related elision.
