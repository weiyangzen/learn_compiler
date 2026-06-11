# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/constexpr-field.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/constexpr-field.cc`
Purpose: debug visibility testcase for `static constexpr` data members. Symbols/deps: template `X<T>::f`, non-template `Y::f`, and globals `x`/`y`. Role/risks/notes: no code uses the fields at runtime, so the file relies on emitted debug/type info rather than execution.
