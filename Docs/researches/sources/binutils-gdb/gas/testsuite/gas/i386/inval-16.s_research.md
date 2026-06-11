# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-16.s`
Purpose: invalid-in-16-bit-mode extension instruction test. Important symbols/config: `.code16; .arch i186`, AVX/AVX512/BMI/LWP/TBM-like mnemonics; integration role: ensures modern opcodes are rejected under early 16-bit CPU selection; risks/study notes: mixed extensions mean diagnostics may identify unsupported ISA, bad mode, or both.
