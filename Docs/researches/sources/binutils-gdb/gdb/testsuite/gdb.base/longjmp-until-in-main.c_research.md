# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/longjmp-until-in-main.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/longjmp-until-in-main.c`
Calls `setjmp`/`longjmp` within `func`, then returns to `main` which has a marked `return 0` line. Integration role is `until`/control-flow behavior around nonlocal jumps; dependencies are `setjmp.h`.
