# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-in-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-in-threads.c`
Purpose: manual inferior function-call test while multiple threads are blocked. Important symbols: `thread_count`, mutex/condvar pair, `incr_thread_count`, `noreturn`, `hand_call`, `all_threads_running`. Integration role: spawns `NR_THREADS` parked threads and provides a clean breakpoint once all are live. Risk: thread synchronization is simple but adequate; no cleanup because the process is debugger-driven.
