# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall.c`
Combines an inferior-call target (`gdb_test_infcall`) with a deliberate double-free. `static volatile int infcall_var` makes repeated debugger-invoked calls observable, while the allocator misuse creates a Valgrind-managed error context afterward. Integration role is testing GDB calls into the inferior under Valgrind; risk is that invalid-memory behavior after the call may dominate control flow.
