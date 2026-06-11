# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.c`
Shared-library load/unload workload. `do_test_load` builds `solib-lib%d` names, `dlopen`s many handles into global `handles`, and `do_test_unload` closes them in forward or reverse order depending on `SOLIB_DLCLOSE_REVERSED_ORDER`; `main` just calls marker `end()`. Depends on `dlopen`/`dlsym` semantics or Windows shims. Risk/study: hard-coded library naming and platform-specific dlopen wrappers are central to the test.
