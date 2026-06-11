# Research: sources/binutils-gdb/gas/testsuite/gas/i386/fp.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/fp.s`
- Purpose: data-directive coverage for floating-point literal parsing and binary layout across multiple formats.
- Important symbols/config: `.tfloat`, `.double`, `.float`, `.single`, `.ds.x`, `.dc.x`, `.dcb.x`, `.hfloat`, `.bfloat16`, many `.p2align` fillers, very small/very large decimal literals, extremely long mantissa input, and symbolic literals like `Inf`, `NaN`, `QNaN`, `SNaN` with signs.
- Dependencies/integration: targets GAS numeric-literal parser, constant folding, special FP token handling, and object-data emission for several FP storage formats.
- Risks/study notes: high-value regression file because literal parsing bugs are subtle. It is about assembler data encoding, not instruction semantics.
