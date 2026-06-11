# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lf.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lf.s`
- Purpose: full-register logical shift immediate coverage.
- Key items: left shifts match arithmetic left behavior, while right shifts use `>>` and therefore zero-fill rather than sign-extend.
- Integration/risk/study: primary contrast file against `c_dsp32shiftim_af.s`; it does not explore saturation or flag effects.
