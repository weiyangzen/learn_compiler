# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp.c`
Purpose: coordinates a worker thread, breakpoints, and dynamic library load/unload to test deleting pending thread breakpoints. Important symbols: `barrier`, `barrier_wait`, `thread_worker`, `breakpt`, `dlopen(SHLIB_NAME)`, `dlsym("foo")`, `dlclose`; dependencies `pthread` and `dl*`. Integration role: three `breakpt` anchors bracket thread completion and DSO lifetime. Risk: depends on build-time `SHLIB_NAME` macro and lazy binding behavior.
