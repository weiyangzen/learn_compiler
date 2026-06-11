# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_sat_aa.S

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_sat_aa.S`
- Purpose/integration: Small accumulator saturation/status test for `A1 = A1 (S), A0 = A0 (S)`, verifying that values survive saturation unchanged in these cases while `ASTAT` exposes `_AN`. It targets accumulator-status interaction more than arithmetic.
- Notables/risks/study notes: Unique dependencies are both `test.h` and `testutils.inc`, with symbolic checks against `_AN` rather than literal integers. The visible risk is simulator disagreement on status-bit naming or on whether saturating an already in-range accumulator should still set the negative flag.
