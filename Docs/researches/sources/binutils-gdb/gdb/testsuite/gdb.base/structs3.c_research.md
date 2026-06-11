# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/structs3.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/structs3.c`
Purpose: nested-struct and typedef alias test. It defines `struct One`, `struct Two` containing `One`, globals `two`, pointers `onep`/`twop`, and `main` writes `onep->x = twop->y`. Study note: small but good for member-path resolution through typedefs and nested aggregates.
