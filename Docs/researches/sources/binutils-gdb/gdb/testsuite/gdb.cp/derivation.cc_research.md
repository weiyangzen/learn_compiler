# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation.cc`
Purpose: inheritance/typedef-shadowing testcase with varied access modes and a virtual-base sub-hierarchy. Symbols/deps: classes `A`..`G`, `Z/ZZ`, namespace `N`, virtual classes `V_*`, and external `foo2()` from `derivation2.cc`. Role/risks/notes: debugger lookup across inherited `value_type` aliases is the main challenge; several classes are intentionally confusing by design.
