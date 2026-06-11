# Research: sources/binutils-gdb/gold/testsuite/ehdr_start_def.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/ehdr_start_def.cc`
User definition of `char __ehdr_start[] = { 'a','b','c','d' }`. Its only purpose is to ensure gold does not override a user-defined `__ehdr_start` with the linker-defined ELF-header symbol.
