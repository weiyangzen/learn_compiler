# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-step-overs.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-step-overs.c`
Purpose: regression for simultaneous breakpoint step-overs in multiple threads. Important symbols: `args[2]`, barrier reuse, `callme`, `child_function_2`, `child_function_3`, `wait_threads`. Integration role: thread 2 and thread 3 each spin through different breakpoint sites while main provides a coordination breakpoint. Risk: reused barrier initialization requires the precise sequence shown here.
