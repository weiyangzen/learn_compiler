# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/kill.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/kill.c`
Purpose: kill-command fixture with optional multithreaded startup. Important symbols: `USE_THREADS` conditional, `setup`, barrier-based worker loops, final `return 0` breakpoint. Integration role: compares killing single-threaded versus threaded inferiors. Risk: background threads never stop on their own in threaded mode.
