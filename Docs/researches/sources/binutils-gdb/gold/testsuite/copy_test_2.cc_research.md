# Research: sources/binutils-gdb/gold/testsuite/copy_test_2.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/copy_test_2.cc`
Defines `long long l = 2` and protected symbol `int ip __attribute__((visibility("protected"))) = 3`. This file drives both normal copy-reloc behavior (`l`) and forbidden protected-copy behavior (`ip`).
