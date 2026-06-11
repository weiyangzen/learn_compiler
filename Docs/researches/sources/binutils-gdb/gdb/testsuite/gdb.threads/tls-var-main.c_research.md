# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var-main.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var-main.c`
Purpose: main executable for delayed-symtab TLS variable lookup tests. Important symbols: only `pthread_testcancel()`. Dependencies/role: intended to link against `tls-var.c`, which keeps the TLS variable in a separate compilation unit. Risks/study notes: all interesting state is outside this file.
