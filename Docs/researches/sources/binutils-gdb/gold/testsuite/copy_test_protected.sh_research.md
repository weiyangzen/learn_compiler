# Research: sources/binutils-gdb/gold/testsuite/copy_test_protected.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/copy_test_protected.sh`
Greps the linker stderr for `protected symbol .ip.` to confirm the expected failure mode. It is diagnostic-text based and therefore mildly brittle, but the semantic intent is clear.
