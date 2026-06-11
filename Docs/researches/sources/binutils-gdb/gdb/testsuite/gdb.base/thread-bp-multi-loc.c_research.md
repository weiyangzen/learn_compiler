# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/thread-bp-multi-loc.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/thread-bp-multi-loc.c`
Purpose: breakpoint-with-multiple-locations test around inlined code. Always-inline `foo()` loops writing `global_var`, `bar()` resets then calls `foo()`, and `main` calls `foo`, `bar`, then `foo` again. Study note: multiple inline expansion sites are what create multi-location breakpoints.
