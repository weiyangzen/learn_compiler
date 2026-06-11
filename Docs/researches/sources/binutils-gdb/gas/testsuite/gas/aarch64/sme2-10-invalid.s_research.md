# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-10-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-10-invalid.s`
Negative tests for grouped-register SIMD arithmetic like `fmax`, using malformed tuple lengths, misaligned tuple starts, wrong scalar lane registers, and mismatched tuple-vs-tuple shapes. It covers both two-register and four-register tuple forms and both scalar-third-operand and tuple-third-operand variants. This is a parser strictness test for SME2 grouped-Z syntax rather than a semantic arithmetic test.
