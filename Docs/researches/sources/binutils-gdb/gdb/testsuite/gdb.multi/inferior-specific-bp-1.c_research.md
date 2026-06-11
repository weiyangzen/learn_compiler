# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/inferior-specific-bp-1.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/inferior-specific-bp-1.c`
Breakpoint-location density testcase with inline expansion. Global `volatile int global_var`, inline `foo`, non-inline `bar`, and `stop_breakpt` give multiple potential stop locations, including “First location of bar.” Depends only on compiler inline support. Study focus is inferior-specific breakpoint resolution when one source line/function may expand into multiple code locations.
