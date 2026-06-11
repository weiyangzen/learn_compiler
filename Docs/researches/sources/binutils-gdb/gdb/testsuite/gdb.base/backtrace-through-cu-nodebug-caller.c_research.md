# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace-through-cu-nodebug-caller.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace-through-cu-nodebug-caller.c`
Purpose: caller-side translation unit for backtrace-across-nodebug-CU tests. `caller` uses a volatile local and subtracts `one` from the callback result to avoid tail-call optimization and to keep a real frame.
