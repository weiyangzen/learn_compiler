# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/switch-threads.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/switch-threads.c`
Purpose: tiny two-thread program for thread switching around repeated `foo()` calls. Important symbols: `foo`, `thread_func`, `pthread_create`, `pthread_join`. Dependencies/role: plain `pthread` program with identical call sites in worker and main to give GDB two simple thread contexts. Risks/study notes: no explicit assertions or watchdog; success is just normal completion.
