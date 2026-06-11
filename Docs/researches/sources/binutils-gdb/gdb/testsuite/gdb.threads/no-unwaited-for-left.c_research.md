# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/no-unwaited-for-left.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/no-unwaited-for-left.c`
Purpose: verifies GDB leaves no unwaited thread events after selectively resuming exiting threads. Important symbols: `main_thread`, barrier, `thread_a` exiting at `break-here`, `thread_b` joining leader, main `pthread_exit` at `break-here-2`. Integration role: two phases cover worker exit and leader exit. Risk: depends on precise thread selection by the debugger.
