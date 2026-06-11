# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-new-thread.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-new-thread.c`
Simple pthread creation/join case where thread function `test` returns at `/* bp.1 */`. It exists to verify branch tracing can be enabled for a newly created thread. Dependencies are pthreads; risk is minimal.
