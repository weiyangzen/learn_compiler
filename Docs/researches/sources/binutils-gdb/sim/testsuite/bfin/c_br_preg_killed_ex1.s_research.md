# Research: sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ex1.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_br_preg_killed_ex1.s`
Purpose: Similar kill regression using `IF !CC JUMP` and explicit EX1 comments. Key items: sequential labels, each with a following instruction that should be killed, ending in unchanged register checks. Integration role: branch annulment across different execution slots. Risks/study notes: companion to `killed_ac.s`, but branch form differs.
