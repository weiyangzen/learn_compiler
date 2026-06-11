# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-default-suffix.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-default-suffix.s`
Purpose: tests default operand-size selection for scalar integer-to-float conversions. Important items are `cvtsi2sd`, `cvtsi2ss`, `vcvtsi2sd/ss`, `vcvtusi2sd/ss`, and newer half-precision `vcvtsi2sh`/`vcvtusi2sh`, including `xmm31` destinations. Integration role is validating how GAS infers memory operand width when suffixes are omitted in 64-bit mode; risk/study note: concise but important for ambiguous mnemonic parsing.
