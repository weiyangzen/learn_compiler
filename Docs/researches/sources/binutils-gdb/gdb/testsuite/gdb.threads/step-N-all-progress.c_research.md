# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-N-all-progress.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-N-all-progress.c`
Purpose: regression for `next N` ensuring all threads continue to make progress. Important symbols: barrier, `thread_func`, breakpoint at `pthread_create`, then `pthread_barrier_wait` and `pthread_join`. Integration role: if GDB fails to resume the worker after part of `next 3`, the join hangs, so the program is a precise progress detector. Risk is minimal and intentional.
