# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a0_pm_a1.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_a0_pm_a1.s`
Purpose: small accumulator ALU regression for `A0 += A1` and `A0 -= A1`, mixing plain and `(W32)` forms and exporting `A0.w` to DREGs. Symbols/config: uses `A0`, `A1`, `R5`, `R6`, and alternating accumulator sources loaded from `R0`-`R2`. Dependencies/integration: tests accumulator arithmetic semantics rather than DREG ALU. Risks/study notes: `(W32)` variants are key here; they can differ from full-precision accumulator behavior in subtle ways.
