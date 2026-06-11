# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-plus-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-plus-threads.c`
Purpose: repeated fork children each creating/joining many threads. Important symbols: `NFORKS`, `NTHREADS`, `fork_child`, parent wait loop with `alarm(180)`. Integration role: combines process creation and short-lived thread groups. Risk: scalable stress can expose scheduling/resource variance.
