# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21.s`
Large MetaG FPU ISA coverage file for GAS, exercising arithmetic, moves, shifts, logical ops, condition codes, immediates, register classes, and memory forms across many `FX.*`, `D*`, `A*`, and pointer operands. It integrates as a broad encoding/regression corpus for MetaG FPU operand decoding; the main study note is that it is exhaustive by pattern rather than semantic flow, so failures usually pinpoint assembler parsing/encoding tables, condition suffix handling, or immediate/addressing-range validation.
