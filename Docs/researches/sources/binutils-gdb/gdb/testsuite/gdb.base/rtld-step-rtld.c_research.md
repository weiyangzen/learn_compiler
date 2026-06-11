# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-rtld.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-rtld.c`
Purpose: custom entry-point test for stepping in an rtld-like binary. `_start()` calls `main()` directly then `_exit(0)`, bypassing normal CRT startup; `foo`, `bar`, and `baz` create a short call graph, and `unistd.h` provides `_exit`. Risk/study note: ABI/startup assumptions are intentional, so portability is limited and FreeBSD caveats are documented inline.
