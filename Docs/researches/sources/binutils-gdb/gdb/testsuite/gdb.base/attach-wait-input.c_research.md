# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/attach-wait-input.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-wait-input.c`
Purpose: attach target that exposes its PID and loops until `should_exit` changes. Important symbols are `should_exit`, `mypid`, and `setup_done`; integration role is giving GDB a known synchronization point before entering the sleep loop.
