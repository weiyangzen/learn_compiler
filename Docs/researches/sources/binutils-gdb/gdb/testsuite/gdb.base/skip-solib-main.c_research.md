# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-main.c`
Purpose: main executable for skip-solib tests. It declares external `square`, calls `square(0)`, stores into `s`, and returns it. Study note: all interesting stepping occurs in the shared library.
