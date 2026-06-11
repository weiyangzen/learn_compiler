# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/cpsizeof.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cpsizeof.cc`
Purpose: `sizeof` testcase over references, pointers, arrays, classes, unions, and enums. Symbols/deps: `Class`, `Union`, `Enum`, array typedefs, and macro `T(N)` that creates refs/pointers then stores `sizeof` results. Role/risks/notes: verifies debugger parsing of `sizeof` through reference variables rather than type literals.
