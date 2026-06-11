# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/info-program.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/info-program.c`
Tests `info program`, optionally with threads under `USE_THREADS`. Important pieces are `done()`, optional `pthread_barrier_t barrier`, `child_thread`, infinite `usleep` loop in `child_function`, and `alarm(300)`; integration role is to stop in a predictable state with one or more threads. Risk is intentional nontermination in threaded mode until GDB intervenes.
