# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lzhi_dr.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lzhi_dr.s`
Purpose: composes a `(Z)` low-half load followed by `.H` writes on D regs, verifying final 32-bit assembly from two independent operations. Integration role is state-transition coverage across immediate forms; risk is limited data diversity, but it is strong for catching partial-write corruption.
