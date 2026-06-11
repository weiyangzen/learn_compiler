# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callsx.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/callsx.c`
Near-clone of `callso.c` for `./so_syx.so` and symbol `sx_cputime`, used to generate a second dynamic-loading profile shape; it logs start/end, loops until `testtime`, and routes teardown through `closesx()`. The important difference is that `closesx()` has `dlclose` compiled out with `#if 0`, so the handle is intentionally retained; risks include persistent DSO state/leaks across invocations, typoed error text (`callso`), and the same singleton/non-thread-safe behavior as `callso.c`.
