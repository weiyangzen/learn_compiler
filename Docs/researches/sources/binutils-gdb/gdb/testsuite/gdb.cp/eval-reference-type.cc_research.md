# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/eval-reference-type.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/eval-reference-type.cc`
Purpose: regression that expression evaluation should accept reference-typed operands. Symbols/deps: anonymous global struct `v_struct` with `int &get()`. Role/risks/notes: assignment through the returned reference is the only meaningful execution.
