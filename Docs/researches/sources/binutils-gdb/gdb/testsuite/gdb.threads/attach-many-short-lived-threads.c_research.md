# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-many-short-lived-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-many-short-lived-threads.c`
Purpose: attach/detach stress with both joinable and detached short-lived threads. Important symbols: `n_threads`, `dthrds_create_mutex`, `joinable_fn`, `detached_fn`, `again`, `SECONDS`; dependency-heavy on `pthread`, `strerror`, `atoi`. Integration role: exercises runtime bookkeeping under constant thread churn and repeated reattach windows. Risks: Linux/glibc-specific `pthread_setname_np`, timeout-driven behavior, and deliberate busy control via globals.
