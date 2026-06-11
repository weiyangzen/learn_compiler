# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.c`
Call-chain target for user-register unwinder tests. `bar()` calls `foo()` where the breakpoint sits, providing a frame that the Python unwinder can choose to claim and populate saved registers for.
