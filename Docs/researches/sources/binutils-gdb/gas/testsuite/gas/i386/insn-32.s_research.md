# Research: sources/binutils-gdb/gas/testsuite/gas/i386/insn-32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/insn-32.s`
Purpose: feature test for GAS `.insn` pseudo-op in 32-bit mode, from raw opcodes to VEX/EVEX encodings, displacement annotations, immediates, and syntax switching. Important symbols/config: label `insn`, local labels `1/2/3`, many `.insn` forms with prefix descriptors (`VEX...`, `EVEX...`, `{vex3}`); integration role: validates declarative instruction construction rather than mnemonic parsing; risks/study notes: this file is primarily about `.insn` grammar and operand binding, so encode-form descriptors are the main symbols to track.
