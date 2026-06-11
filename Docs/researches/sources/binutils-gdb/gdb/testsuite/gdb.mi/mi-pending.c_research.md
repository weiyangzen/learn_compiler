# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-pending.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-pending.c`
Pending-breakpoint multithreaded loader test: calls `pendfunc`, then starts threads that `dlopen` `mi-pendshr2.sl`, resolve `pendfunc3`, and call it. Dependencies are `dlfcn`, `pthread`, and companion DSOs; the main study point is that both normal and dynamically introduced symbols are present, with threaded loading adding race potential.
