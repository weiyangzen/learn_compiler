# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v1.s`
Purpose: checks which full-width instructions compress to 16-bit NDS32 encodings, version 1 set. Symbols/config: carefully chosen registers/immediates/offsets around compressibility boundaries. Integration role: verifies relaxation/compression decisions for moves, ALU ops, loads/stores, jumps, and compares. Risks/study: boundary constants like 7/31/508 are the main study points.
