# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/pending.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pending.c`
Pending-breakpoint/shared-library MI target that exercises both static and dynamically loaded symbols. `pendfunc` is linked in normally, `pendfunc2` is found via `dlopen`/`dlsym`, and `marker()` provides stable probe points before and after load/use. Depends on `<dlfcn.h>` and on companion shared objects `pendshr1`/`pendshr2`. Risk/study: hard-coded `pendshr2.sl` name is platform/build-system sensitive.
