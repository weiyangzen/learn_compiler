# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var.c`
Purpose: defines a TLS variable in a different compilation unit. Important symbols: `__thread const char *tls_var = "hello"`. Dependencies/role: comment explicitly says the separate CU is to exercise delayed full symtab expansion. Risks/study notes: no code path; symbol placement is the test.
