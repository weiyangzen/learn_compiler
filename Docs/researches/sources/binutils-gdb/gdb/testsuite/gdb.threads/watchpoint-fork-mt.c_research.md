# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-mt.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-mt.c`
Purpose: multithreaded watchpoint/fork stress target covering validity before fork and after successive forks. Important symbols: volatile `var`, `step`, `thread`, `start`, `forkoff`, comments like `validity-thread-A/B` and `after-fork1/2-A/B`. Dependencies/role: shares `watchpoint-fork.h`; uses `sched_yield` loops to serialise thread progress so GDB can observe watchpoint replication/removal behavior. Risks/study notes: `FOLLOW_CHILD` changes behavior by recreating worker threads after fork in the child path.
