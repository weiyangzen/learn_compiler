# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.c`
Thread-exit ordering fixture. Two child threads exit in a controlled order using a barrier and `pthread_join`, so Python `thread_exited` events can be checked deterministically, with the main thread’s exit as a third event.
