# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt.c`
Purpose: main translation unit for partial-symbol-table backtrace tests. It defines `bar`, declares `foo`, and calls `foo(12345)` from `main`, forming a cross-TU call chain with `share-psymtabs-bt-2.c`. Study note: the value is in cross-file symbol loading/backtrace reconstruction.
