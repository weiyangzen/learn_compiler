# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-nodebug.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-nodebug.c`
Simple object file likely intended to be built without debug info: `func_nodebug(int neg)` returns `-neg`, and global `unresolved = 20` provides a cross-object symbol. Its role is to combine debug and nodebug objects in compile tests. Study note: the source is intentionally plain because the absence of debug info is the feature.
