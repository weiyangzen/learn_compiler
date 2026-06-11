# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/threads.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/threads.c`
Purpose: multi-thread DAP fixture. It uses `pthread_barrier_t`, spawns `NUM` threads that wait then sleep forever, synchronizes in `main`, calls `all_started()`, prints, then sleeps; dependencies are `<pthread.h>`, `<stdio.h>`, `<unistd.h>`, `<stdlib.h>`. Study note: barrier synchronization ensures threads exist before the debugger inspects them.
