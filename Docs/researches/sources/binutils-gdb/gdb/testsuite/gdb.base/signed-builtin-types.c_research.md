# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/signed-builtin-types.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signed-builtin-types.c`
Purpose: main executable consuming `foo()` from the companion library. `main` stores `foo()` into `result` and returns it, giving GDB a simple cross-object typed call/result. Study note: all interesting type metadata lives in the library globals.
