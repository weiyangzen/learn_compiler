# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr_uu.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_dr_uu.s`
Purpose: unsigned companion to the DREG-vs-DREG compare test, focusing on `(IU)` behavior for `<` and `<=` over the same value patterns. Symbols/config: important distinction is explicit `(IU)` on non-equality compares while still sampling raw `ASTAT`. Dependencies/integration: complements the signed test by locking down unsigned ordering semantics in the simulator. Risks/study notes: useful for spotting sign-extension mistakes or incorrect reuse of signed compare microcode.
