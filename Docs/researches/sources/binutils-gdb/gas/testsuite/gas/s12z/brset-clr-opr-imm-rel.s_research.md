# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-opr-imm-rel.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-opr-imm-rel.s`
Purpose: positive coverage for memory-operand bit branch with immediate bit numbers and relative targets. Symbols/config: `brset`/`brclr` with `.b/.w/.l`, varied addressing, and `*+N` targets. Dependencies/integration: branch-distance encoding and bit-index validation by width. Risks/study: good displacement-range sampler.
