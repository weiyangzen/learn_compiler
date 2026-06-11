# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_l_pr.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_l_pr.s`
Purpose: low-half writes on pointer registers with high halves preserved as `0xFFFF`. Important symbols are `P1-P5`, `FP`, `SP`; role is pointer-register low-half coverage, and the main risk is lack of follow-on pointer arithmetic or load/store use.
