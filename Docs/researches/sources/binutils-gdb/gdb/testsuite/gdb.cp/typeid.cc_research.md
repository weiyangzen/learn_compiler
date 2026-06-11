# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/typeid.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/typeid.cc`
Purpose: `typeid` coverage for scalar, pointer, array, object, and polymorphic base-pointer cases. Important symbols are polymorphic hierarchy `Base`/`VB1`/`VB2`/`Derived`, globals `b`, `vb1`, `vb2`, `bv`, and locals binding `const std::type_info&`; dependency is `<typeinfo>`. Risk/study note: the apparent typo `VB1 *vb2 = &d;` still keeps multiple base pointers in play.
