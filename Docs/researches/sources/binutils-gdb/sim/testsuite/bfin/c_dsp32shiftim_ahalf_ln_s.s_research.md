# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln_s.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln_s.s`
- Purpose: saturated counterpart to `c_dsp32shiftim_ahalf_ln.s`, checking signed halfword clamp behavior.
- Key items: `(S)` forms force many results to `0x7FFF`/`0x8000` in `.L` or `.H`, while preserving the untouched halfword.
- Integration/risk/study: especially valuable for per-halfword saturation logic; the file does not inspect ASTAT saturation bits.
