# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/break-on-_exit.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/break-on-_exit.c`
Optimization-area testcase for stopping on `_exit`. `main` calls `_exit(0)` directly, then has unreachable `return 0`. Depends on `<unistd.h>`. Study note: bypasses normal libc exit handling and stack unwinding.
