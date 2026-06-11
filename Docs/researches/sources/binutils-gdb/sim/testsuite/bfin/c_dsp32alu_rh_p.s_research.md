# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_p.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_p.s`
Purpose: addition counterpart to `rh_m.s`, stressing `Rn.H`/`Rn.L` halfword writes with nonsaturating and saturating packed adds. Symbols/config: most ops are `... + ... (NS)` with final blocks using `(S)` and mixed lane destinations. Dependencies/integration: another precise lane-routing regression for halfword ALU forms. Risks/study notes: compare directly with `rh_m.s` to isolate whether a problem is in add/sub arithmetic or halfword selection.
