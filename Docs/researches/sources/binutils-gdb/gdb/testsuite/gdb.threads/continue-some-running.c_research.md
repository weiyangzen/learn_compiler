# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-some-running.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-some-running.c`
Purpose: partial-continue test where some threads remain running and later all exit together. Important symbols: `NUM_THREADS`, two barriers, `threads_started`, `gdb_watchdog(30)` from `gdb_watchdog.h`. Integration role: workers block at well-defined phases so GDB can resume subsets without losing joinability. Risk: external watchdog helper is required but not shown here.
