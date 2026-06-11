# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_h.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_h.s`
Purpose: indexed halfword-load test for `W [Pn + imm] (Z)`. Important symbols: `P3` and `SP` are preserved via `I0/I2` while `loadsym` uses `I1/I3`; the test covers `P1/P2/P3/P4/P5/FP/SP` with both positive and negative displacements and checks zero-extension into full 32-bit `R` registers. Integration role: extends indexed-load coverage from bytes to halfwords and adds more base-register variants. Risks/study notes: correctness depends on halfword alignment semantics as implemented by the simulator; because values are zero-extended, this file does not detect sign-extension bugs.
