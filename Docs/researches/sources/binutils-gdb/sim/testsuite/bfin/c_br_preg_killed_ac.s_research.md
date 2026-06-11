# Research: sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ac.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ac.s`
Purpose: Regression that predicted/conditional PC-relative jumps kill following instructions that would otherwise touch arithmetic/cache-relevant state. Key items: many `JUMP (PC + P4)` stages with “killed” comments on ALU, logic, load/store, and immediate instructions; final register invariants remain unchanged. Integration role: branch kill semantics for P-register-relative jumps. Risks/study notes: the comments are the core spec here; use them to see which following instruction should be annulled.
