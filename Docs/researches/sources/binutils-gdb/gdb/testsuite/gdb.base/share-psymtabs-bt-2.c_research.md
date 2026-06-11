# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt-2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt-2.c`
Purpose: second translation unit for partial-symbol-table backtrace tests. It defines `foo(int)` calling external `bar(int)`, integrating with `share-psymtabs-bt.c` to create a cross-file stack chain. Study note: intentionally tiny so psymtab loading behavior dominates.
