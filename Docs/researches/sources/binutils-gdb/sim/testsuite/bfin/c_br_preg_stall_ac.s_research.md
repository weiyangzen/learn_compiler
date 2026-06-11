# Research: sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ac.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_stall_ac.s`
Purpose: Branch-stall regression for PC-relative jumps where surrounding operations must not corrupt visible state. Key items: stack scratch on `SP`, saving/loading `P2` through memory, `JUMP (PC + P2)`, and invariant register checks. Integration role: stall timing correctness rather than kill correctness. Risks/study notes: the initial `SP += -12` comment matters; this test assumes writable stack.
