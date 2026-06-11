# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-core.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-core.c`
Purpose: creates a core with a TLS variable present. Important symbols: `int __thread foo = 0xdeadbeef`, `thread_proc` aborts, `pthread_join`. Dependencies/role: `pthread` plus TLS storage; abort in the worker ensures a core reflects thread-local state. Risks/study notes: main never reaches normal completion if abort is enabled.
