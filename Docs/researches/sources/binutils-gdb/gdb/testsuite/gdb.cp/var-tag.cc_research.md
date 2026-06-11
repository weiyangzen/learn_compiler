# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/var-tag.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/var-tag.cc`
Purpose: main var/tag collision corpus across class members and globals. It defines class `C` with nested `C1`, `E1`, `U1` and identically named member objects, then repeats the pattern for global `S`, `E`, `U`, plus separate unrelated `CC`, `SS`, `EE`, `UU`. Study note: `C::global()` intentionally collides lexically with global variable `global`, making this a dense lookup fixture.
