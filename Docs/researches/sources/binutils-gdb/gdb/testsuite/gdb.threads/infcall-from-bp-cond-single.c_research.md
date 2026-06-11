# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-single.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-single.c`
Purpose: single-thread-focus version of breakpoint-condition infcall tests with controlled startup/finish of peer threads. Important symbols: semaphores `startup_semaphore`/`finish_semaphore`, mutex `mutex`, `return_true`, `return_false`, `stop_marker`. Integration role: thread 0 passes the conditional-breakpoint site only after all other threads are known to exist. Risk: semaphore sequencing is crucial; missing returns in `worker_func` are tolerated for test code.
