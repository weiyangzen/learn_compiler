# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh_s.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh_s.s`
- Purpose: saturated vector halfword arithmetic shifts using `(V, S)`.
- Key items: left shifts clamp lanes independently to `0x7FFF/0x8000`; right-shift vector results match the non-saturating file.
- Integration/risk/study: strong per-lane saturation coverage; no explicit ASTAT validation.
