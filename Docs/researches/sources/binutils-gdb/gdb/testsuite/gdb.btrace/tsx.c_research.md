# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/tsx.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tsx.c`
C driver that declares external `test()` and calls it, relying on the assembly companion to execute TSX instructions. It provides a normal entry point for debugger tracing of transactional memory instructions. Study note: all TSX semantics live in the `.S` file.
