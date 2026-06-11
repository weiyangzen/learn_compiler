# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/break-while-running.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/break-while-running.c`
Purpose: tests breakpoints inserted while threads are already running. Important symbols: `barrier`, `second_child`, `breakpoint_function`, two child loops, `wait_threads`; dependency `pthread_barrier_t`. Integration role: two workers call the same breakpoint site conditionally, allowing GDB to choose which thread trips based on `second_child`. Risk: infinite loops rely on debugger termination.
