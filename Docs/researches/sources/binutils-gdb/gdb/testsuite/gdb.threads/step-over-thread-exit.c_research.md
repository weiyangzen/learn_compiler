# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit.c`
Purpose: repeated thread-exit step-over regression. Important symbols: `thread_func` calling `my_exit(0)`, configurable `n_threads`, post-loop `sleep(3)`. Integration role: many short-lived threads ensure GDB sees thread-exit events before process exit. Risk: dependency on helper syscall wrapper and no useful behavior if it returns.
