# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr.s`
**Purpose:** Baseline `dsp32mult` direct-register test for halfword-by-halfword multiply forms and destination packing. **Symbols/config:** Uses assignments like `R4.H = R0.L * R0.L, R4.L = ...` across low/high operand combinations, including “mix order” cases where source and destination overlap. **Deps/integration:** Blackfin simulator test with no accumulator state, focused on multiply datapaths and halfword routing. **Risks/study notes:** Excellent file for learning the raw register form encoding matrix; overlapping reads/writes are an intentional hazard area.
