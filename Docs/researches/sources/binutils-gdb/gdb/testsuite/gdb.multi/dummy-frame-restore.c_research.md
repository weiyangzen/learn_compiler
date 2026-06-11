# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/dummy-frame-restore.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/dummy-frame-restore.c`
Simple call graph used to test dummy-frame restoration. Static `f1`, `f2`, exported `commonfun`, and `main` calling `f1` then `f2` provide multiple symbol names with trivial bodies. No dependencies. Study note: the exported `commonfun` likely serves cross-binary symbol disambiguation in the tests.
