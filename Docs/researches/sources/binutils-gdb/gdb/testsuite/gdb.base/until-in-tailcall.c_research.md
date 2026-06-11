# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/until-in-tailcall.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/until-in-tailcall.c`
Purpose: `until` behavior around optimized tail calls. `normal_function` and `tailcall_function` are `noinline,noclone`, with the latter intended to compile as a tail call; `worker_func` increments `global_var` around a marked line, and `main` computes `result = tailcall_function(42)`, subtracts `global_var`, then calls `worker_func()`. Risk/study note: the test only makes sense if the compiler actually emits a tail call at `-O2`.
