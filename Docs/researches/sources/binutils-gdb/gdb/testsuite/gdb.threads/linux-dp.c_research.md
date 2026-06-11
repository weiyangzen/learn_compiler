# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/linux-dp.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/linux-dp.c`
Purpose: dining philosophers workload for broad LinuxThreads/NPTL thread inspection. Important symbols: mutex ordering comments, `stdout_mutex`, `random_mutex`, `fork_mutex`, `shared_printf`, `shared_random`, `philosopher`; dependencies `select`, `rand`, many pthread primitives. Integration role: rich, long-running concurrent behavior with visible per-thread output and predictable lock structure. Risks/study notes: intentionally infinite, uses global shared state heavily, and the last philosopher reverses fork order to avoid deadlock.
