# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_flag_ccmv_depend.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flag_ccmv_depend.S`
Purpose: Dependency/stall regression where `CC` set by various producers is consumed by `ccmov` instructions around ALU, MAC, and shift ops. Key items: mixed sources of `CC` (`R7`, comparisons, `A0==A1`, `A0<A1`), conditional moves into data and pointer registers, and final `CHECKREG` state. Integration role: pipeline dependency correctness for condition-code consumers. Risks/study notes: excellent study file for cross-pipeline `CC` hazards.
