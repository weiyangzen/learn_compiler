# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-attach.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-attach.c`
Process-plus-thread attach target that runs for about 120 seconds in both main and worker thread. `thread_func` and `main` both sleep in loops before a final join. Depends on pthreads and `sleep`. Integration role is long-lived attachability with more than one thread.
