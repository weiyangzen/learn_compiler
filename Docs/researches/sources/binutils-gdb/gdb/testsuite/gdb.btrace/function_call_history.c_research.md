# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/function_call_history.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/function_call_history.c`
Call-history fixture with trivial `inc(int)` and recursive `fib(int)`. `main` accumulates values in a loop, then does `fib(3)` before hitting marked breakpoints, producing a short but nested call tree for btrace inspection. Risk is low; note that `j` is not explicitly initialized before accumulation, so the numerical result is not meaningful, only the call structure is.
