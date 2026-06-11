# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace.c`
Purpose: straightforward backtrace fixture with `main -> foo -> bar -> baz`. Important config is `noinline` plus `ATTRIBUTE_NOCLONE` on each function to preserve the frame chain for GDB.
