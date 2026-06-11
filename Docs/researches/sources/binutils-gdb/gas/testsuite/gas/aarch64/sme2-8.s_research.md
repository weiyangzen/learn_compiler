# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8.s`
Positive test for `zero { zt0 }`, `movt` transfers between `x` registers and `zt0` slots, `ldr`/`str` of `zt0`, and `luti2`/`luti4` table lookups. Important coverage includes valid slot indices, tuple forms over `.b/.h/.s`, and edge register groups near `z31`; this file exercises the SME2 table-register surface and corresponding encoders. Risk/study: the lookup tests show that legal source lane ranges depend on tuple width and whether the operation is `luti2` or `luti4`.
