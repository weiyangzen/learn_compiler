# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/tailcall-msym.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tailcall-msym.c`
Purpose: test tail-call reasoning when manual/minimal symbols overlap code. `caller()` invokes `callee()` and then increments `global_var` twice as filler where a fake `dummy_func` symbol may later overlap; `main` just calls `caller()`. Study note: the post-call filler is essential because the test wants code after the call site.
