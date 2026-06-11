# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gfni.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gfni.s`
Purpose: 64-bit test for GFNI instructions on XMM operands and memory sources.

Important symbols/configuration: `.text`, `_start`, AT&T and Intel syntax. Covered instructions are `gf2p8mulb`, `gf2p8affineqb`, and `gf2p8affineinvqb`, with immediate values `0xab` and `123`, plus memory operands using a large indexed displacement and a disp8-friendly `2032(%rdx)`.

Dependencies: depends on GFNI mnemonic support, immediate parsing, XMM/memory operand typing, and Intel-size keywords.

Integration role: compact positive corpus for GFNI encoding acceptance.

Risks: only XMM-width forms are visible; wider vector variants are not exercised here. Large negative displacement and disp8 cases are sampled but not exhaustively.

Study notes: the two affine instructions differ only by inversion behavior in the mnemonic, making this file useful for spotting parser mix-ups between closely related opcodes.
