# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi.c`
Threaded watchpoint target with three volatile globals `a`, `b`, `c`. Worker sets `b` and `c`, `marker_exit` sets `a`, and `main` asserts successful `pthread_create`/`join`. Depends on pthreads and `assert`. Integration role is checking watchpoints across worker-thread writes and final main-thread write.
