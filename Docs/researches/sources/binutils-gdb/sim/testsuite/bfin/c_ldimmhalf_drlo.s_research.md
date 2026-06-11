# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_drlo.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_drlo.s`
Purpose: validates writes to `Rn.L`, including the preserved-high-half case from `INIT_R_REGS -1` and the zeroed-register case. It integrates as the low-half counterpart to the high-half test; main study note is that `.L` assignment does not sign-extend and only replaces the low 16 bits.
