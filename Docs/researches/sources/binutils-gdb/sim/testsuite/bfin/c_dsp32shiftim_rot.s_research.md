# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_rot.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_rot.s`
- Purpose: tests immediate rotate on full 32-bit data registers with both positive and negative counts.
- Key items: `ROT Rn BY imm` and `ROT Rn BY -imm` cover counts like `1`, `5`, `24`, `31`, and `-22`.
- Integration/risk/study: useful for barrel-shifter wraparound semantics and sign handling of negative counts; flags are not inspected.
