# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/pointer-to-member.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pointer-to-member.cc`
Purpose: tiny inherited pointer-to-data-member testcase. Symbols/deps: `A::i`, `B : A`, `B::j`, and global `int B::*ptm = &B::i`. Role/risks/notes: focuses on pointing at an inherited non-static member through the derived type.
