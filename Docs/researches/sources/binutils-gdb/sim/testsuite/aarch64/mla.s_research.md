# Research: sources/binutils-gdb/sim/testsuite/aarch64/mla.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/mla.s`
Purpose: Verifies non-widening vector multiply-accumulate `mla` for `.8b/.16b/.4h/.8h/.2s/.4s`. Key items: `input` loaded into `q0`, expected-result tables `m8b`..`m4s`, `movi v1,#1` seed, and compares of `v1.d[]` against memory constants; depends on `testutils.inc`. Integration role: checks arithmetic semantics and lane widths for AdvSIMD multiply-add. Risks/study notes: expected tables are precomputed golden values, so any failure could come from multiply, accumulation, lane width, or endianness assumptions.
