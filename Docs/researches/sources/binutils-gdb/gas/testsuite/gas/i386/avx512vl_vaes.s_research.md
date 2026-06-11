# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_vaes.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl_vaes.s`
Purpose: positive test for `AVX512VL+VAES` xmm/ymm instructions, including ordinary and forced `{evex}` forms. It exercises `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast` with register/memory operands and disp8 boundaries in both syntaxes; integration role is ensuring GAS accepts EVEX-encoded VAES, not only legacy/VEX forms. Risk: prefix-selection bugs where `{evex}` is ignored or rejected incorrectly.
