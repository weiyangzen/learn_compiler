# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-reloc.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-reloc.s`
`auipc t0,%pcrel_hi(sym)` then `lw t0,%pcrel_lo(_start)(t0)`. Purpose is checking PCREL_LO anchor/reference semantics when the low relocation names `_start` rather than the AUIPC label.
