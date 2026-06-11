# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-shared.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-shared.c`
Purpose: shared-object side of the `tls-main.c` test. Important symbols: `__thread int i_tls = 1`, `foo()`, `pthread_testcancel()`. Dependencies/role: intentionally defines a conflicting TLS symbol name so the main executable can verify correct namespace/module resolution. Risks/study notes: result value distinguishes main TLS (`2`) from shared TLS (`1`).
