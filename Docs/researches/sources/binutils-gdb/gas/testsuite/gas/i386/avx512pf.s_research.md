# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512pf.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512pf.s`
Purpose: positive test for 32-bit `AVX512PF` gather/scatter prefetch instructions. It enumerates `vgatherpf*` and `vscatterpf*` variants with ymm/zmm index registers plus mask operands in both syntaxes, so the parser and encoder must accept vector-index addressing forms correctly. Risks are mostly syntax/ModRM/SIB handling and ensuring gather/scatter prefetch mnemonics stay distinct despite repeated-looking operand patterns.
