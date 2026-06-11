# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_st_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstiifp_st_preg.s`
Purpose: frame-pointer-relative stores of pointer-register values. Important symbols: several groups overwrite `P1/P2/P4/P5` with full `imm32` patterns, store them at negative `FP` offsets, then reload into `R` registers for verification. Integration role: confirms FP-relative store instructions preserve full pointer-register payloads, not truncated halves. Risks/study notes: `FP` itself is only the base here, never a stored source, so that specific source case is not covered.
