# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/vdso.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/vdso.c`
Calls `gettimeofday(&tv, 0)` then returns. This forces execution into libc/vDSO paths so the branch-trace layer can observe or filter vDSO execution. Dependency is `<sys/time.h>`; risk is platform-specific implementation choice between kernel/vDSO/libc.
