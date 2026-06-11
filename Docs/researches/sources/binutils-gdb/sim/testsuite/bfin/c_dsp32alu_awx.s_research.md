# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_awx.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_awx.s`
Purpose: mixed accumulator read/write test covering `.L/.H/.x`, accumulator arithmetic result moves like `R5 = ( A0 += A1 )`, and packed halfword exports. Symbols/config: uses `A0`, `A1`, `.w`, `.x`, and combined forms returning ALU results directly into registers. Dependencies/integration: broader accumulator datapath regression than `alhwx.s`. Risks/study notes: several expected values depend on saturating accumulator result paths, so this file is useful when direct accumulator-return instructions misbehave.
