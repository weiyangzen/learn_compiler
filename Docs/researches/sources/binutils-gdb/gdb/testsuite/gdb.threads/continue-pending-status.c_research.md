# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-status.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-status.c`
Purpose: exercises continue when a breakpoint triggers after multiple threads exist and one non-event thread can be selected. Important symbols: `barrier`, `NUM_THREADS`, `thread_function` infinite loop breakpoint, `alarm(300)`. Integration role: barrier ensures both workers exist before the breakpoint is hit. Risk: deliberate endless looping.
