# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/foll-fork-other-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/foll-fork-other-thread.c`
Purpose: follow-fork regression where a non-current thread performs `fork`/`vfork` via `FORK_FUNC`. Important symbols: `stop_looping`, worker `gdb_forker_thread`, `sleep_a_bit`, main loop with `break here`; dependencies `pthread`, `waitpid`, `errno`. Integration role: main thread remains in a simple stepping loop while another thread forks and reaps. Risk: build-time macro `FORK_FUNC` changes semantics.
