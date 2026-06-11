# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/inf-thr-count.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/inf-thr-count.c`
Purpose: tests inferior thread count transitions visible to GDB. Important symbols: `spin`, `stage`, `thread_func`, `breakpt`; worker sets `stage=1`, main sets `stage=2` after join. Integration role: GDB can observe counts before creation, after creation, and after exit. Risk: relies on GDB mutating `spin` to make progress.
