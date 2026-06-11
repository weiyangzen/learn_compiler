# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/fp_cvt_int.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/fp_cvt_int.s`
Macro-generated exhaustive scalar FP/int and FP/fixed conversion test across `S/D`, all fractional-bit counts `0..64`, and related `fmov` transfer forms. Important symbols are `do_cvtf`, `do_fcvt`, `fcvts_with_fbits_wrapper`; integration role is broad conversion encoder coverage, and the main study note is that the macros encode ISA rules such as when 32-bit fixed-point forms stop being legal.
