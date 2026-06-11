# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.c`
Broad finish-breakpoint target covering ordinary returns, inlined calls, loops, `setjmp`/`longjmp`, and `exec`/`exit` paths. Important symbols are `increase*`, `test*`, `call_longjmp*`, and `test_exec_exit`; integration role is to exercise both successful finish stops and out-of-scope/non-returning scenarios.
