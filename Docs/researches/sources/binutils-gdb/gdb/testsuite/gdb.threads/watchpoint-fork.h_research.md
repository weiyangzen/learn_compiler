# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork.h

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork.h`
Purpose: common interface/header for watchpoint-after-fork tests. Important symbols/config: `_GNU_SOURCE`, conditional `THREAD` exports for `step` and `thread`, extern `var`, `marker`, `forkoff`. Dependencies/role: coordinates both single-thread and multithread variants. Risks/study notes: the only logic is interface selection via `THREAD`.
