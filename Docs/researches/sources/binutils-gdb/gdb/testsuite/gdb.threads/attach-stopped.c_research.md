# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-stopped.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-stopped.c`
Purpose: attach to an already externally stopped program, optionally threaded. Important symbols: `func` with very long sleeps, `USE_THREADS` conditional. Integration role: gives a process that remains idle long enough to be manually signaled/stopped. Risk: depends on external signal orchestration.
