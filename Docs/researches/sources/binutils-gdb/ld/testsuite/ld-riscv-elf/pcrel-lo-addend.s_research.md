# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend.s`
Two `auipc/addi` address sequences to `tdata`, where `%pcrel_lo` references `.text` and `.text+12`. Purpose is checking PCREL_LO addends across labels rather than exact AUIPC anchors.
