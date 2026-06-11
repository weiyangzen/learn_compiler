# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size.h

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size.h`
Purpose: declares polymorphic `struct A` with only a virtual destructor. That alone is enough to make `A` non-trivial and emit vtable-related debug metadata once completed elsewhere. Integration role is deferred type completion.
