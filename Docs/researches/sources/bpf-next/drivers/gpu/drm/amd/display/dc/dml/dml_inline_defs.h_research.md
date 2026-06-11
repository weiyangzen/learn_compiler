# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_inline_defs.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_inline_defs.h`
- Purpose: common inline math and utility layer used throughout DML code, wrapping lower-level `dcn_bw_*` helpers with DML naming.
- Important symbols: `dml_min/max` families, `dml_ceil/floor/round`, `dml_pow`, `dml_fmod`, `dml_round_to_multiple()`, `dml_abs()`, and `dml_log2()`.
- Dependencies: includes `dcn_calc_math.h` for actual numeric operations and `dml_logger.h` for consistent inclusion in DML translation units.
- Integration role: keeps the spreadsheet-derived DML code readable by using short, domain-specific helper names instead of direct kernel math helpers.
- Risks: `dml_log2(double)` is not a true logarithm; it inspects the IEEE-754 exponent bits and is only correct for the power-of-two-style values this code expects. It is representation- and aliasing-sensitive. The zero-granularity guards in `dml_ceil/floor` return `0`, which can hide caller bugs.
- Study notes: many DML formulas assume powers of two and exact binary encodings, so this header is part of the implementation contract, not just convenience code.
