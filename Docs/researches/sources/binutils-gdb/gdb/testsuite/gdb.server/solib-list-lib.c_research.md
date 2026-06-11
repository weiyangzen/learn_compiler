# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/solib-list-lib.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/solib-list-lib.c`
Purpose: shared-library half of a solib enumeration test. Important symbols: static `libvar`, exported `libfunc`, and `raise(SIGUSR1)`; dependency `signal.h`. Integration role: forces a signal inside a DSO and returns data from library scope. Risk: behavior depends on signal handling policy in the harness.
