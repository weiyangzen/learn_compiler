# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop3.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_byteop3.s`
Purpose: tests `BYTEOP3P` low/high mask-generation behavior over two source-pair orderings. Symbols/config: only `(LO)` and `(HI)` forms are used, producing characteristic `0x00FF...`/`0xFF00...` patterns. Dependencies/integration: compact regression for byte-wise compare/select style logic. Risks/study notes: easy-to-read outputs make this a useful sanity test when byte-lane predicates break.
