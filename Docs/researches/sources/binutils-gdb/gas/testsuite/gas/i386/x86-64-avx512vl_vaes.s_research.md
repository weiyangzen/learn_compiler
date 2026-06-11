# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_vaes.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_vaes.s`
Purpose: tests `AVX512VL,VAES` xmm/ymm encodings for `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast`. Important details are width coverage, memory operands, and disp8 boundary cases in both syntaxes. Integration role is validating that VAES VL forms assemble correctly without zmm-specific machinery; risk/study note: no masks or broadcasts here, so the focus is narrower than many other AVX-512 files.
