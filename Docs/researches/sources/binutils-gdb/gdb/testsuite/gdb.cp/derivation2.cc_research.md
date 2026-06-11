# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation2.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation2.cc`
Purpose: companion CU for cross-file symbol lookup in inheritance tests. Symbols/deps: local `A2/D2` and `foo2()` mutating a `D2` instance. Role/risks/notes: duplicates the shape of some types from `derivation.cc` without sharing them, which is useful for CU boundary checks.
