# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rtti.h

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rtti.h`
Purpose: shared declarations for RTTI tests split across translation units. It defines polymorphic base `Base2`, derived `C2`, further derived `D2`, nested namespace type `n2::n3::C3`, and factory declarations `create2`/`create3`. Integration role is cross-TU RTTI/type identity coverage; risk centers on emitted RTTI completeness across units.
