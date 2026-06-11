# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/access-mem-running.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/access-mem-running.c`
Purpose: inferior for testing memory access while the process keeps running. Important symbols are `global_counter`, `global_var`, and `maybe_stop_here`; integration role is producing a slowly changing value with predictable timing via `usleep(5000)`.
