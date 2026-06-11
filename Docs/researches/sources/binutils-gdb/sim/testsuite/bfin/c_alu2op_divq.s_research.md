# Research: sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_divq.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_alu2op_divq.s`
Purpose: Generated-style regression for `DIVQ` across many operand/count patterns. Key items: `DIVQ (Rn,Rm)` sequences after loading different low halves like `1`, `-1`, `31`, `-31`, `15`, `-15`, `24`, `-24`; checks all destination registers. Integration role: division-step instruction semantics and quotient/remainder state evolution. Risks/study notes: the instruction is iterative and non-obvious; this file is mostly useful as a golden-output corpus.
