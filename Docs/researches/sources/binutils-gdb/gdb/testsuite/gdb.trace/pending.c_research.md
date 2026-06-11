# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/pending.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/pending.c`
Purpose: tests pending tracepoints across late-loaded DSOs. Important symbols: `pendfunc`, `marker`, `dlopen("pendshr2.sl")`, `dlsym("pendfunc2")`. Dependencies/role: initial calls hit code in one object, then another shared object is loaded and invoked. Risks/study notes: loader failure paths are explicit numeric returns.
