# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-disp.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-disp.s`
Purpose: tests 64-bit displacement/immediate boundary handling and sign interpretation. Important items are loads/stores using `0x7fffffff`, `-0x80000000`, `0xffffffff80000000`, and Intel `offset` plus segment-prefixed absolute memory references. Integration role is checking how GAS encodes 32-bit displacements and absolute addresses in 64-bit mode; risk/study note: good study material for sign-extension edge cases.
