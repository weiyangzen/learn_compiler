# Research: sources/binutils-gdb/gas/testsuite/gas/i386/simd.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/simd.s`
Very large SIMD corpus spanning SSE/SSE2/SSE4-style ops, mixed memory widths, conditional `.ifndef use16`, and both syntaxes; `_start` is the anchor and the file is reused by `simd16.s`; role is general operand typing/disassembly coverage; risk is mode-sensitive address handling and many width-specific aliases.
