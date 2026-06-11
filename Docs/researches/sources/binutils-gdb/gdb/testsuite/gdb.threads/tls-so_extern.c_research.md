# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern.c`
Purpose: defines exported TLS pointers for external-reference tests. Important symbols: `__thread void *so_extern`, `so_extern2`. Dependencies/role: no functions; paired with `tls-so_extern_main.c` to validate TLS address identity across threads. Risks/study notes: symbol visibility and per-thread storage are the point, not execution.
