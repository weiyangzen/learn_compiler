# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/attach-deleted-exec.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-deleted-exec.c`
Purpose: attach testcase for a process whose executable may be deleted after startup. It sets `alarm(60)` and loops with `usleep`, making a durable attach target with little internal state.
