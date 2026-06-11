# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug-pie.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug-pie.c`
Purpose: TLS variable in a PIE/no-debug-info setting. Important symbols: `__thread int thread_local_var = 42`, `pthread_testcancel()`. Dependencies/role: forces link against pthread even with `--as-needed`; useful for symbol/TLS lookup tests without debug info. Risks/study notes: intentionally trivial runtime.
