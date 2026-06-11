# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstii_st_preg.s`
Purpose: immediate-offset stores of pointer-register values. Important symbols: pointer sources are varied across groups, written to `P1`, `P2`, `P4`, `P5`, and `FP` based locations, then read back into data registers for comparison. Integration role: validates that direct store forms accept pointer-register sources and preserve full 32-bit values. Risks/study notes: coverage is narrower than the data-register store tests because fewer destinations and offsets are sampled.
