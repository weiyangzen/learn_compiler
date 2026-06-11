# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/tids.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/tids.c`
Thread tree testcase with nested thread creation. `thread_function1` creates `child_thread[1]`, both worker functions loop forever sleeping, and `main` creates/join attempts under `alarm(300)`. Depends on pthreads. Study note: this creates parent/child thread relationships for TID/GID reporting tests.
