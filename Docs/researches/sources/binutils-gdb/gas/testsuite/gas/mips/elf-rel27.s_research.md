# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel27.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel27.s`
Self-referential local-label relocation test using `li %hi(.L0)`, `addiu %lo(.L0)`, and a branch back to `.L0`. It verifies that hi/lo relocation pairing works with nearby local labels and reuse after definition.
