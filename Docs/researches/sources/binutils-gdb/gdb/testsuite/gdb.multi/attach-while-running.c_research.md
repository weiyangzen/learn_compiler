# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-while-running.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-while-running.c`
Simple attach-while-running target. Global `global_var = 123` gives inspectable state, and `main` sleeps for 30 seconds. Depends on `<unistd.h>`. Study note: the function omits an explicit return, but the point is only a live process.
