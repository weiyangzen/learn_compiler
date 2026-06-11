# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/threxit-hop-specific.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threxit-hop-specific.c`
Purpose: tests stepping/hopping over a thread-specific breakpoint after another thread exits. Important symbols: `thread_function` calls `pthread_exit`, `hop_me`, breakpoint comments at `hop_me()` and `exit(0)`. Dependencies/role: `pthread_join` ensures the created thread is gone before main crosses the breakpointed site. Risks/study notes: very small program; all debugger interest is in exact stop locations.
