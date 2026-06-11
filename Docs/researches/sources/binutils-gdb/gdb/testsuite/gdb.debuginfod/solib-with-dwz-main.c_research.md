# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-main.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-main.c`
Purpose: executable driving the DWZ/debuginfod shared libraries. It defines `breakpt` to satisfy the inline helper, then calls `do_callback(bar_func)`. Study note: the callback path means the crash occurs inside a different DSO than the call site, which is good for symbol/source recovery tests.
