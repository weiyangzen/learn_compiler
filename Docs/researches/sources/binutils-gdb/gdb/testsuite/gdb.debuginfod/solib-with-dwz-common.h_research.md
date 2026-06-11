# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-common.h

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-common.h`
Purpose: shared inline helper header used by both foo and bar libraries. It declares `breakpt(int,int)` and defines `always_inline` `add_some_int` that may call `breakpt` before returning `a + b`. Study note: inline code shared across DSOs is likely the exact DWZ/debug-info edge.
