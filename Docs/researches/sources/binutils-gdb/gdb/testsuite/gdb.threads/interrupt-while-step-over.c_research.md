# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupt-while-step-over.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupt-while-step-over.c`
Purpose: interrupt during breakpoint step-over stress with many threads. Important symbols: `NUM_THREADS`, `threads_started_barrier`, `infinite_loop`, `all_started`; workers and main all spin on `dummy++` breakpoint site. Integration role: ensures lots of simultaneous step-over candidates before an interrupt. Risk: no `pthread_create` result checks and deliberately endless loops.
