# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/templates.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/templates.cc`
Purpose: large legacy template/operator/demangling corpus. It spans overloaded free functions `f`/`g`, operator-heavy classes `T1`/`T2`, generic containers `T5`, many template kinds (`Foo`, `Bar`, `Baz`, `Qux`, `Qux1`, `Spec`, `Garply`, `Foozle`), explicit instantiations, and templated operators `<` and `<<`. Study note: this is a broad symbol-surface generator rather than an algorithm; the main risks are compiler/version-specific mangling and debug info variation.
