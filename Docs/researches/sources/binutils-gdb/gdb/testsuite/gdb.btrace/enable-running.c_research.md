# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-running.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-running.c`
Concurrent tracing stress case spawning three worker threads plus running `test(NULL)` in `main`. `test` repeatedly sleeps so GDB has time to enable tracing while threads are already alive. Risk is timing/scheduling dependent, but the long sleeps intentionally widen the window.
