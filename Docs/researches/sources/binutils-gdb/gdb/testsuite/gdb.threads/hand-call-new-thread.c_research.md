# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-new-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-new-thread.c`
Purpose: tests hand calls that create new threads. Important symbols: `foo`, endless `thread_function`, `new_thread` creating `NTHREADS` worker loops. Integration role: debugger can call `new_thread()` inside the inferior to force thread announcements during an infcall. Risk: created threads never terminate.
