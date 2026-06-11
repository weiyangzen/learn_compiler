# Research: sources/binutils-gdb/gdb/testsuite/gdb.replay/missing-thread.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.replay/missing-thread.c`
Creates a worker thread, waits for a condition variable notification, then sends `SIGTRAP` to the worker with `pthread_kill` and attempts `pthread_join`. The worker loops forever after signaling readiness, so the program is intentionally trap/hang oriented; dependencies are pthreads and signal APIs, and the main study point is thread bookkeeping around replay when a trapped thread becomes problematic.
