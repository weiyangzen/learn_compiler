# Research: sources/binutils-gdb/gas/testsuite/gas/i386/comments.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/comments.s`
Purpose: lexer test for comment placement inside and around AVX512 tokens. It uses block comments, end-of-line `#` comments, and an `.irp` loop to stress tokenization of mnemonics, registers, and decorators like `%zmm0`. Risk is accidental comment stripping inside tokens, especially in EVEX-era syntax.
