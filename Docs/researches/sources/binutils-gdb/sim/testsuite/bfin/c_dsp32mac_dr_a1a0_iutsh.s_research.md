# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0_iutsh.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0_iutsh.s`
- Purpose/integration: Mode-combination stress test for paired `A1`/`A0` writeback, mixing `(IS)`, `(FU)`, `(M)`, `(T)`, `(IH)`, `(S2RND)`, `(IU)`, `(TFU)`, and `(ISS2)` in one file. It validates that the dual-accumulator dual-half forms keep mode selection independent for the `A1` and `A0` sides.
- Notables/risks/study notes: This is probably the highest semantic-complexity MAC test in the group because each side of the paired write can use a different extraction/rounding mode. The `P1`-`P5` and `FP` snapshots are essential study aids: they capture intermediate `A1.w`/`A0.w` states so failures can be localized to one side of the dual operation.
