# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/access-mem-running-thread-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/access-mem-running-thread-exit.c`
Purpose: stresses memory access while threads rapidly exit and the leader calls `pthread_exit`. Important symbols: `global_var`, `create_thread`, heap-owned `struct thread_arg`, recursive `thread_fn`, `setup_done`; dependencies are `pthread`, `assert`, `malloc`, `strerror`. Integration role: creates many transient threads plus parent-join chains to enlarge races around thread death. Risk: intentionally racy/high-churn test; leaks the final transferred `thread_arg` by design.
