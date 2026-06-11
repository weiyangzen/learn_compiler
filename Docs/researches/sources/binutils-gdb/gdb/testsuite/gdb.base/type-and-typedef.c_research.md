# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/type-and-typedef.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-and-typedef.c`
Purpose: exercise debugger handling of structs and typedefs that share or intentionally mismatch names. It defines `struct foo` plus typedef `foo`, distinct `struct bar`, typedef `bar` aliased to `struct foo`, one-line `typedef struct baz ... baz`, then volatile globals `obj1..obj5` of each naming form; `main` sums their `.b` fields. Study note: this is specifically about name resolution, not data flow.
