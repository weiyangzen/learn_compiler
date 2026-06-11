# Research: sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ex1.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ex1.s`
Purpose: Similar stall regression using conditional branch plus EX1-side instructions. Key items: `IF !CC JUMP LABEL1`, then `JUMP (PC + P1)` and a killed `JUMP (PC + P2)` path. Integration role: verifies branch stall/annul behavior in a slightly different pipeline arrangement. Risks/study notes: useful paired with `stall_ac.s`.
