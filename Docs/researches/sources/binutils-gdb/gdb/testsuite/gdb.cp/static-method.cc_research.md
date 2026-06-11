# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/static-method.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/static-method.cc`
Purpose: tests lookup of static functions inside anonymous namespaces and classes. Symbols are `xxx::func`, `xxx::A::func`, wrapper `test_function`, and `main`’s loop; `x` is used uninitialized, but the sum’s value does not matter. Study note: anonymous-namespace qualification is likely the target edge case.
