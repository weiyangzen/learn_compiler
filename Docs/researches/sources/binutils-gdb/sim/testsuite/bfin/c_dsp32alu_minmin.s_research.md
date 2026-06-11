# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_minmin.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_minmin.s`
Purpose: packed/variant `MIN (V)` regression mirroring `maxmax.s`. Symbols/config: `(V)` is present on all `MIN` instructions, and expected results show lane-wise selection effects. Dependencies/integration: important for simulators that distinguish scalar and packed compare-min instructions. Risks/study notes: lane packing can make results non-obvious; use this as an oracle, not as a quick mental-check file.
