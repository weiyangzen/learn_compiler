# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/attach.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach.c`
Purpose: classic attach target that spins until GDB writes `should_exit`. Important dependencies are `gdb_watchdog(60)` and globals `bidule`/`should_exit`; study note is that the busy loop intentionally maximizes attach responsiveness.
