# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/static-typedef-print.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/static-typedef-print.cc`
Purpose: tests static members whose type comes from a private typedef of the class itself. `A` defines `typedef A type`, `operator==`, and static `const type INSTANCE`; `main` compares a local `A` against `A::INSTANCE`. Study note: this combines typedef expansion, self-type naming, and static object display.
