# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_m.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_m.s`
Purpose: tests halfword-destination subtraction forms, mostly writing `Rn.H = ... (NS)` with many source-half combinations and a final saturating mini-block. Symbols/config: low-half/high-half interactions are central; the last two blocks introduce `(S)` to force saturation behavior. Dependencies/integration: verifies halfword lane routing and arithmetic mode selection in DSP32 ALU. Risks/study notes: the file is excellent for learning which source half each syntax variant consumes.
