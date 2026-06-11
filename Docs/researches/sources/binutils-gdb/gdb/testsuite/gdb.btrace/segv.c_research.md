# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/segv.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/segv.c`
Another crash-oriented branch-trace target: `test()` calls through uninitialized function pointer `fun`, causing fault on indirect call. This isolates call-site tracing into a failing indirect branch rather than a null data dereference. Study note: the interesting event is the invalid call instruction itself.
