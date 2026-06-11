# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi.s`
Purpose: validates 64-bit zmm `AVX512VBMI` instructions `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`. Important details are mask/zero-mask variants, memory operands, broadcast forms for `vpmultishiftqb`, and `Disp8` boundary values. Integration role is to exercise EVEX tuple/broadcast encoding plus AT&T/Intel syntax mappings; risk/study note: good encoding-shape coverage, but no invalid tuple/broadcast tests.
