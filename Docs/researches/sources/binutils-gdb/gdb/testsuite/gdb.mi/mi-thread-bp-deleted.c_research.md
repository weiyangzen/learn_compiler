# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-thread-bp-deleted.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-thread-bp-deleted.c`
Thread-specific-breakpoint deletion test with a barrier-synchronized worker thread, `breakpt()` markers before and after a long `spin()`, and global `do_spin` so GDB can shorten the wait. It depends on pthread barriers and sleep, and the main study note is that the long-running section exists specifically to create time for async MI commands.
