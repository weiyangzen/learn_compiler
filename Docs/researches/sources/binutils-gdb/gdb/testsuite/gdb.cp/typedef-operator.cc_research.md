# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/typedef-operator.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/typedef-operator.cc`
Purpose: tests operator lookup through a typedef alias. `C` defines `operator*()`, typedef `D` aliases `C`, and `main` returns `*v` where `v` is a `D&`. Study note: the edge is preserving operator association with the underlying class, not the alias spelling.
