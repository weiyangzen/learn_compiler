# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/static-optimized-out.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/static-optimized-out.c`
Single `static int aaa;` TU used to test optimized-out/static-symbol handling. There is no `main`, so it is likely compiled into some larger scenario or inspected as an object. No dependencies. Study note: the lack of references invites optimization/symbol-elision behavior.
