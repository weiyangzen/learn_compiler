# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-cmd-user-context.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-cmd-user-context.c`
Multi-threaded infinite-loop target for MI command-context tests: child threads spin in `child_sub_function`, `main` waits until they are ready, then spins too. Important symbols are `unblock_main`, the labeled loop lines, and `alarm(20)` as a fail-safe; integration role is exercising thread-specific command execution against live, busy threads.
