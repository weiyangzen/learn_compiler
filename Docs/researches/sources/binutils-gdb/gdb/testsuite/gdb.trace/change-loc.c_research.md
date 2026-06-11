# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc.c`
Purpose: main driver for tracepoint-location changes across a `dlopen`/`dlsym`/`dlclose` lifecycle. Important symbols: `marker`, `func(3)`, `func4()`, `dlopen("change-loc-2.sl")`, `dlsym("func2")`. Dependencies/role: `dlfcn.h` plus `change-loc.h`; `marker()` sites bracket before-load, after-load, and after-close states. Risks/study notes: returns `1`/`2` on loader failures, which the test harness can observe directly.
