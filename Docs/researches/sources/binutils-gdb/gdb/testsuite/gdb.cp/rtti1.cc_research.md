# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rtti1.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rtti1.cc`
Purpose: first RTTI implementation unit plus runtime driver. It defines analogous `n1` polymorphic classes, implements `create1`, provides `refer_to` overloads to pin objects in optimized builds, and calls `n2` factories/functions from `rtti.h`. Study note: cross-namespace and cross-TU allocation patterns are the real test surface, not the trivial runtime.
