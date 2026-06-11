# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-evthreads.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-evthreads.c`
Threaded signal/breakpoint sequencing target. It creates nested threads where `thread3` raises `SIGUSR1`, and joins are arranged to reduce event-order races; test sensitivity is still high because scheduling and signal delivery timing remain platform dependent.
