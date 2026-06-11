# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/mttest.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/mttest.c`
Synthetic multithreading benchmark for gprofng display tests: `main` allocates aligned `workStruct_t` storage, calibrates `loop_count` via `compute_set`, and runs `locktest()` across `scripttab` scenarios such as `lock_global`, `trylock_global`, `lock_local`, `cond_*`, and `sema_global`, recording wall/CPU/sync timings in `Workblk` fields and emitting `mttest.acct`. It depends on external `gethrtime/gethrvtime`, pthreads/semaphores, and optional Linux `clone`/futex paths; study the conditional `CLONE`/`BOUND` models, queueing via `fetch_work`, and output aggregation in `dump_arrays`, and note nonportable/fragile areas such as manual clone stacks, `element` pointer bumping/leak, `cond_timeout_global` using two mutexes for one flag, and timing/assert assumptions tied to process/LWP identity.
