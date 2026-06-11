# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t02_mova.s

Source group: `group-000380-3976d1b0c5ce`
Grouped report: `Docs/researches/groups/group-000380-3976d1b0c5ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t02_mova.s`
- Purpose: focused disassembly corpus for `mova` addressing forms on H8/300SX. Unlike `mov`, these cases exercise address calculation/result formation rather than plain data transfer.
- Important symbols/configuration: `.h8300sx`, `.text`, `.global _start`, and `_start` only; there are no helper labels besides the entry symbol. The file ends with the same `.note.GNU-stack` marker as the other tests.
- Important instruction coverage: `mova/b.c`, `mova/w.c`, `mova/l.c` and corresponding `.l` forms, across 16-bit and 32-bit displacements; index by `r3l.b` and `r3.w`; more unusual memory-indirect typed operands like `@(disp,@er2.b)`, `@(disp,@er2.w)`, and variants with post/pre increment, decrement, and nested indexed addressing.
- Dependencies/integration role: depends on assembler/disassembler agreement on H8/300SX `mova` syntax, especially the typed suffix conventions (`.b`, `.w`, `.l`, `.c`) and multi-level addressing forms. It complements `t01_mov.s` by isolating address-form decoding that might otherwise be buried in generic move coverage.
- Risks: the syntax is dense and non-obvious, so this file is particularly sensitive to parser and pretty-printer drift; nested addressing forms are easy to misencode in comments; without nearby explanatory comments, future maintainers must infer intent from opcode patterns alone.
- Study notes: read this as a matrix of displacement size × index width × indirect base form. The first block covers simpler register-indexed cases; later blocks move into memory-indirect bases, which are the most exotic and likely the reason this file exists separately.
