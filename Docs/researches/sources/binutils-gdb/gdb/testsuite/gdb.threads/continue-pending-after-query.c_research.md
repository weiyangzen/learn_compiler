# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-after-query.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-after-query.c`
Purpose: checks continuing with pending breakpoints/status after thread queries. Important symbols: static `global`, `break_function`, worker thread calling same breakpoint site as main. Integration role: two threads hit identical source location, useful for pending-event ordering. Risk is minimal.
