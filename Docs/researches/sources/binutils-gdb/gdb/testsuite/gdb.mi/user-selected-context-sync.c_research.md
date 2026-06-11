# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/user-selected-context-sync.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/user-selected-context-sync.c`
Threaded synchronization testcase for user-selected thread/context updates. Uses `pthread_barrier_t barrier`, `child_sub_function` and a main-thread infinite toggle loop with explicit breakpoint comments on both thread and main paths; `alarm(20)` ensures eventual exit. Depends on pthread barriers and `alarm`. Study note: barriers guarantee both worker threads are live before entering the breakpoint loops.
