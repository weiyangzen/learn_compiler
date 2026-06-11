# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dr_lo.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dr_lo.s`
Purpose: counterpart to the previous file for low-half writes `Rn.L = W [Pn]`. Important symbols: same base-pointer matrix, but expectations place the halfword in bits 15:0 with upper bits zero because registers were initialized to zero. Integration role: covers partial-register load semantics for the low half. Risks/study notes: as with the high-half test, zeroed initial registers mean preservation of the untouched half is not actually stressed.
