# Research: sources/binutils-gdb/sim/testsuite/bfin/eu_dsp32mac_s.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/eu_dsp32mac_s.s`
Purpose: check scaled MAC behavior and rounding forms. The first block verifies `R2.H = ( A1 = R1.L * R0.L ), A0 += ... (S2RND)` produces the expected rounded high-half, while the second uses extreme halfwords and `ISS2`/`M` forms to confirm the rounded/saturated low result and that flags are cleared/updated appropriately. Integration role: DSP32 MAC scaling semantics.
