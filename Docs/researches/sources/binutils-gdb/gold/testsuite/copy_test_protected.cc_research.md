# Research: sources/binutils-gdb/gold/testsuite/copy_test_protected.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/copy_test_protected.cc`
Executable that directly references protected symbol `ip`, expecting a link-time error because a copy relocation cannot be created. It is intentionally not a runnable test; the important dependency is linker diagnostics, not runtime.
