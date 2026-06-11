# Research: sources/binutils-gdb/gas/testsuite/gas/arc/cpu-em-err.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-em-err.s`
Purpose: architecture gating negative test for `.cpu em`. Important symbols/config: `sub_s r15,r2,r15` with expected error. Dependencies: EM core feature table and register constraints. Integration role: ensures `.cpu em` alone does not imply code-density support. Risks/study: pairs with `cpu-em4-err.s`.
