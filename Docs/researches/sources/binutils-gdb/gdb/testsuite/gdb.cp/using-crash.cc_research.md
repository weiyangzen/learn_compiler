# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/using-crash.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/using-crash.cc`
Purpose: regression fixture for `using` declarations on inherited members. `c1` derives from `b1` and exposes `b1::x` with `using`; `foo` only creates a null `c1*`, keeping the type in scope. Study note: the likely bug target is symbol/type processing at function scope before the full class definition.
