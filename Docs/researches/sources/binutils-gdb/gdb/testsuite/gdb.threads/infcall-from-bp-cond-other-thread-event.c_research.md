# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-other-thread-event.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-other-thread-event.c`
Purpose: breakpoint-condition infcall regression where one thread’s condition function deliberately releases another thread that may hit another breakpoint or segfault path. Important symbols: `condition_core_func`, `condition_true_func`, `condition_false_func`, `raise_signal`, `worker_func`, `stop_marker`; dependencies `pthread_mutex`, `sched_yield`, `sleep`. Integration role: forces complex event interleaving while evaluating a breakpoint condition. Risk: intentionally nondeterministic scheduling, mitigated only by yield/sleep.
