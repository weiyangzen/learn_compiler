# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af_s.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af_s.s`
- Purpose: same full-register arithmetic shift coverage, but left shifts use saturated form `(S)`.
- Key items: expected saturation endpoints `0x7FFFFFFF` and `0x80000000` show signed clamp behavior; right-shift checks match non-saturating arithmetic semantics.
- Integration/risk/study: good signed-overflow regression file; saturation flags are still not checked, only final register contents.
