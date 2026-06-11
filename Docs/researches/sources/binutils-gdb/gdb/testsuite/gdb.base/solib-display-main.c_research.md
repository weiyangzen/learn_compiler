# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-main.c`
Purpose: executable side for display tests. It defines `main_global`, local/static locals in `bar()` with a marked return expression, calls `bar()`, then returns `foo()` from the library. Study note: this gives GDB both local/static/main and DSO globals to display in one run.
