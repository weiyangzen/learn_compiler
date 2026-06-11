# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/scope-hw-watch-disable.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope-hw-watch-disable.c`
Purpose: tiny scope/watchpoint lifetime fixture. `main` mutates locals `a` and `b` through a few assignments, giving GDB line/scope transitions with no control-flow noise. Study note: useful for checking automatic disabling of scope-limited hardware watchpoints.
