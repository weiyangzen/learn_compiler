# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-main.c`
Purpose: long-lived executable for overlap tests. `main` sleeps for 60 seconds and returns `1`, giving GDB time to inspect loaded overlapping symbols. Study note: the sleep is the point.
