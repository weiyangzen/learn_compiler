# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-main.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-main.c`
Purpose: executable counterpart for overlapping symbol names. It declares external `foo`, defines local `foo3` and local `foo2`, prints `"in main"`, calls library `foo()`, then local `foo3()`. Study note: having both main and DSO define `foo2` is useful for symbol lookup ambiguity tests even though `foo2` is not called.
