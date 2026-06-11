# Research: sources/binutils-gdb/gas/testsuite/gas/msp430/reloc-lo-430x.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/msp430/reloc-lo-430x.s`
Purpose: tests `lo()` relocation handling on MSP430X. Symbols/config: `foo` does `MOV.W #lo (P), R8`, `main` uses `CALLA #foo`, `P` is 4-byte `.bss`. Integration role: relocation/encoding coverage for low-part symbol extraction with 20-bit-capable instruction set. Risks/study: `CALLA`/`RETA` distinguish MSP430X mode from base MSP430.
