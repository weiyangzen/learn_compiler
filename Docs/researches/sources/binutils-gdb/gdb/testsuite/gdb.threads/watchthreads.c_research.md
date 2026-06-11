# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads.c`
Purpose: classic multi-thread watchpoint target where each thread increments its own slot in `args`. Important symbols: `NUM=5`, `args`, `thread_function`, deliberate `usleep(1)` on the watched line. Dependencies/role: simple `pthread` program whose source comments explain determinism and why `usleep` keeps the PC on the triggering line. Risks/study notes: main also calls `thread_function` directly for index `NUM`, so `args[NUM]` is the main-thread slot.
