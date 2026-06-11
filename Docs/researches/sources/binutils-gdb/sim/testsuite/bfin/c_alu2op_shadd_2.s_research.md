# Research: sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_shadd_2.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_shadd_2.s`
Purpose: Same pattern as `shadd_1.s` but with left shift by 2. Key items: `(Ra + Rb) << 2` blocks and expected outputs. Integration role: combined add/shift datapath coverage for a different immediate. Risks/study notes: compare with `shadd_1.s` for shift-stage issues.
