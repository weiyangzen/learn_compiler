# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn_s.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn_s.s`
- Purpose: saturated-labeled version of the previous arithmetic right-shift file.
- Key items: instruction forms and expected results are effectively the same as the non-`_s` variant because right shifts do not saturate here.
- Integration/risk/study: likely exists to keep opcode-form coverage symmetric; useful for confirming `(S)` does not perturb arithmetic right-shift results.
