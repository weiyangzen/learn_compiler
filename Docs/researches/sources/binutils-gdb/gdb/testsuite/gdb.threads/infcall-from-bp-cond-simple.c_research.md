# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-simple.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-simple.c`
Purpose: smaller infcall-from-breakpoint-condition fixture with helper functions returning true/false, segfaulting, or containing nested breakpoints. Important symbols: `is_matching_tid`, `return_true`, `return_false`, `function_that_segfaults`, `function_with_breakpoint`, `worker_func`, `stop_marker`. Integration role: lets the test script evaluate different condition-side inferior calls against several threads. Risk: helpers intentionally crash or nest events.
