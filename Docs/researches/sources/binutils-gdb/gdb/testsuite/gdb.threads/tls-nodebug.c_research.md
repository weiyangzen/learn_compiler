# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug.c`
Purpose: non-PIE variant of the same no-debug-info TLS access case. Important symbols: `thread_local_var`, `pthread_testcancel()`. Dependencies/role: simplest possible inferior carrying a TLS symbol in the binary. Risks/study notes: behavior difference versus PIE is entirely in build/link configuration, not source flow.
