# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-random-signal.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-random-signal.c`
Purpose: instruction-stepping with an asynchronously delivered ignored-by-default signal. Important symbols: `main_thread`, worker `start` sending `SIGCHLD` to main, two breakpoint sites. Integration role: random signal arrival should not derail `stepi`. Risk: relies on default `SIGCHLD` disposition and scheduler timing.
