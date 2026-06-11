# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callso.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callso.c`
Implements the `callso` workload by `dlopen`ing `./so_syn.so`, resolving `so_cputime`, repeatedly invoking it until `testtime` expires, then logging timing with `wlog`/`whrvlog`; the static `so_object` makes DSO lifetime explicit through `closeso()`. It depends on `dlfcn.h`, `errno`, and `stopwatch.h` globals (`testtime`, `gethrtime`, `gethrvtime`); study it with `so_syn.c`, and note single-threaded/global-state assumptions, old-style `int (*)()` typing, and that both caller and callee are independently time-bounded so one invocation may already consume the whole window.
