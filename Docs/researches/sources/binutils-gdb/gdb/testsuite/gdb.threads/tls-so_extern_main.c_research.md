# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern_main.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern_main.c`
Purpose: exercises reads/writes of external TLS variables from main and spawned threads. Important symbols: `extern __thread void *so_extern`, `so_extern2`, `tls_ptr`, `pthread_create`/`join`. Dependencies/role: paired with `tls-so_extern.c`; assigns each TLS variable its own address so GDB can inspect per-thread values. Risks/study notes: `tls_ptr(NULL)` is called both in main and workers to provide multiple thread contexts at the same source line.
