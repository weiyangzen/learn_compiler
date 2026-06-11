# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-successive-infcall.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-successive-infcall.c`
Purpose: repeated inferior-function-call test across several worker threads. Important symbols: `THREADCOUNT`, `print_barrier`, `threads[]`, `thread_ids[]`, `get_value`, `fast_fib`, `thread_function`. Integration role: synchronized workers compute at a common marker so GDB can make successive calls while thread context is stable. Risk: `thread_function` lacks explicit return, but the test is primarily breakpoint/scheduling oriented.
