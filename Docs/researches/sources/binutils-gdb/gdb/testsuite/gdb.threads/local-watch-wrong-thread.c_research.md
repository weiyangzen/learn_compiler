# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/local-watch-wrong-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/local-watch-wrong-thread.c`
Purpose: local watchpoint regression ensuring GDB attributes changes to the correct thread. Important symbols: `args[2]`, `thread_function0_1` breakpoint wrapper, `thread_function1`, per-thread increment loops. Integration role: two threads mutate different array slots at similar cadence. Risk: results from `pthread_create` are ignored.
