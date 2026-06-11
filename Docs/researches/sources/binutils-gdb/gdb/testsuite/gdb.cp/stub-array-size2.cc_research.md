# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size2.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size2.cc`
Purpose: completes `A` by defining `A::~A()`. This pairs with the declaration-only header and array definition TU to create cross-TU type completion behavior. Study note: runtime is irrelevant; the destructor body just forces the full type into another object file.
