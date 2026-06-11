# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rl.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rl.s`
- Purpose: tests `SIGNBITS` on `Rn.L`, including zero, single-bit, negative halfword, and dense leading-sign patterns.
- Key items: mixes source/dest aliasing, preserved high halves, and counts such as `0x000F`, `0x0005`, `0x0002`.
- Integration/risk/study: complements the `R` and `R.H` variants by isolating low-half behavior; expected values show that only `.L` changes while upper halves remain intact.
