# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512ifma_vl.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512ifma_vl.s`
Purpose: same IFMA coverage, but for `AVX512IFMA+VL` xmm/ymm encodings. Important configuration is lane-size-specific broadcast (`1to2`, `1to4`) and matching disp8 thresholds per vector width; this file checks that VL alters both legal operand sizes and displacement compression rules. Main risk is width-sensitive acceptance bugs where zmm-only rules leak into VL forms or vice versa.
