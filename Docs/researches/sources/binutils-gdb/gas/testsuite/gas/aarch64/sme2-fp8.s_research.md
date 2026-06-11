# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8.s`
Positive macro-driven acceptance test for SME2 FP8 conversions (`bf1cvt`, `bf2cvt`, `f1cvt`, `fcvtn`, `bfcvt`, `fcvt`, etc.) and `fscale`. The macros encode valid pair/quad tuple starts, legal FP8/BF16/F16/F32 width relationships, and both scalar-vector and tuple-vector exponent scaling; integration role is broad parser/encoder coverage for the FP8 SME2 extension. Study note: the comments explain the semantic grouping better than most tests, especially how FPMR scaling modes map onto instruction families.
