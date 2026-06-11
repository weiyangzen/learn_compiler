# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel26.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel26.s`
Large COMDAT text/rodata relocation stress file with `.cpload`, `%got`, `%call16`, local branches, and a grouped read-only table containing `.gpword $L924`. It is a complex integration test for relocations inside COMDAT group members, especially with mixed local/global/table-driven control flow.
