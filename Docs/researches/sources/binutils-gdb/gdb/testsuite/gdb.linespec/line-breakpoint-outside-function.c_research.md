# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/line-breakpoint-outside-function.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/line-breakpoint-outside-function.c`
Dual-mode source: when `THE_LIB_PATH` is undefined it builds a shared library exposing `the_lib_func` with a breakpoint comment outside any user-defined function in the main executable; otherwise it is a loader using `dlopen`/`dlsym` to invoke that library function. It integrates as a line-breakpoint-on-shared-lib test, with dependencies on `dlfcn`, `assert`, and compile-time macro configuration.
