# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-trips-on-watchpoint.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-trips-on-watchpoint.c`
Purpose: watchpoint-versus-step-over regression. Important symbols: `watch_me`, `other`, worker writes `watch_me = 1` at the breakpoint site, main infinite wait loop. Integration role: lets GDB test a watchpoint trigger arriving while stepping over another thread’s breakpoint. Risk: endless unless debugger intervenes.
