# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cmpccxadd.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-cmpccxadd.s`
Purpose: very broad coverage for the `CMPccXADD` family in 64-bit mode. Important items are many condition-code-derived mnemonics, 32-bit and 64-bit memory destinations, large/negative displacements annotated as expected `Disp32`, and both syntax modes with reversed operand order. Integration role is exercising a large generated mnemonic table and exact memory-operand encoding rules; risk/study note: high breadth makes it valuable for regression detection, but the file is mechanically repetitive and hard to audit manually.
