# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/queue-signal.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/queue-signal.c`
Purpose: queued-signal handling test across multiple threads with pending signals. Important symbols: `ready`, per-signal atomic flags, thread-count condvar, `sigusr1_thread_function`, `sigusr2_thread_function`, `all_threads_running`, `all_threads_done`. Integration role: one worker self-sends `SIGUSR1`, another is meant to receive a debugger-injected `SIGUSR2`, and main receives `SIGABRT`. Risk: progression depends on GDB setting `ready` and injecting signals in the intended order.
