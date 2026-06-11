# Research: sources/binutils-gdb/sim/testsuite/or1k/fpu-unordered.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/fpu-unordered.S`
- Purpose/config: small OR1K single-precision unordered-compare regression. It loads `pi` and `e`, synthesizes a NaN via `0/0`, and checks `lf.sfuge.s`, `lf.sfun.s`, and `lf.sfueq.s` through the flag bit.
- Key symbols/deps/integration/risks: depends on the reporting helpers and direct `SPR_SR_F` reads. Integration role is FPU compare/NaN behavior; risk is minimal coverage outside unordered comparisons and NaN synthesis.
