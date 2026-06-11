# Research: sources/bpf-next/arch/m68k/math-emu/fp_util.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_util.S`
Provides the emulator’s low-level conversion, normalization, rounding, final-status, and common exit routines. Important symbols include `fp_conv_*` converters, `fp_normalize_*` routines for extended/double/single precision, integer conversion generators, `fp_finalrounding*`, `fp_finaltest`, `fp_final`, plus `fp_ill`/`fp_end`. This file is the numeric and status-management backbone of the emulator; study should focus on how it translates between packed formats and `fp_ext`, sets FPSR exception/accrued bits, and applies precision-dependent rounding.
