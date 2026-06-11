# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-lib.c`
Purpose: shared-library provider of full definitions for types that are opaque or empty in the main program. It defines filled structs/unions named `struct_libtype_*` and `union_libtype_*` plus global instances to force emission. Study note: paired with `type-opaque-main.c` to test whether GDB can resolve opaque types from loaded DSOs.
