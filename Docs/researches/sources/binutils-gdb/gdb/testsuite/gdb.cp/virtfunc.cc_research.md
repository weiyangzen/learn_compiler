# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/virtfunc.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/virtfunc.cc`
Purpose: classic virtual-function stress test with multiple inheritance, virtual bases, abstract base `AD`, and many pointer views into shared objects. Important symbols are classes `VA/VB/V/A/B/C/D/E`, the global object/pointer matrix, `init`, macro `TEST`, and `test_calls()` checking dispatch results. Integration role is method dispatch and this-pointer adjustment under many inheritance paths; risks are high layout/compiler sensitivity by design.
