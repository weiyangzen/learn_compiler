# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-alias.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-alias.s`
Purpose: MIPS16 alias/pseudo-instruction fixture. Key symbols/config: `.set mips16`, function `foo`, aliases `la`, `lw`, `dla`, `ld` against object `bar`, then `.set nomips16`. Integration: tests how MIPS16 disassembly prints load-address/load-data aliases. Risks/study: pseudo-op expansion may vary with mode and address size.
