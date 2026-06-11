# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-2a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-2a.s`
`auipc` to `ll`, then two loads using `%pcrel_lo(.LA0)` and `%pcrel_lo(.LA0+0x4)`. Purpose is legal addend handling on PCREL_LO with nearby offsets.
