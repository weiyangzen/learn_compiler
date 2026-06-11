# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_xh.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_dr_xh.s`
Purpose: indexed halfword-load regression for sign-extending `W [Pn + imm] (X)`. Important symbols: same base-register coverage as the zero-ext halfword test, but expectations explicitly require `0xFFFF....` results for halfwords with bit 15 set. Integration role: verifies that the simulator distinguishes `XH` behavior from `(Z)` halfword loads while keeping indexed-address generation constant. Risks/study notes: only selected offsets exercise negative halfwords; address-generation bugs could still hide if they land on repeated signed values.
