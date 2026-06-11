# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/re-set-overloaded.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/re-set-overloaded.cc`
Purpose: fixture for overloaded constructor resolution in `C`. The globals `a` and `b(1)` force both default and `int` constructors into debug info and symbol tables. Risk is low runtime-wise; the test value is purely overload metadata.
