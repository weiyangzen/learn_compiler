# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/subtypes.h

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/subtypes.h`
Purpose: shared declarations for subtype tests. `foobar<T>` defines local structs inside a template, and `Outer` declares scoped enum `Oenum`, forward-declared nested `Inner`, pointer `p`, and constructor. Risk/study note: useful for seeing which nested/local types are materialized only on instantiation.
