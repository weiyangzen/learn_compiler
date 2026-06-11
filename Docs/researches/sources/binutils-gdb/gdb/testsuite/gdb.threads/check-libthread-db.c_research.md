# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/check-libthread-db.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/check-libthread-db.c`
Purpose: validates per-thread `errno` and libthread_db awareness. Important symbols: `start_threads_barrier`, `break_here`, `thread_routine`, main-thread `errno=23`, worker `errno=42`; dependencies `pthread`, `errno`, `strerror`. Integration role: both threads set distinct TLS-backed `errno` values before the breakpoint region. Risk: worker loops forever, so progress depends on GDB intervention.
