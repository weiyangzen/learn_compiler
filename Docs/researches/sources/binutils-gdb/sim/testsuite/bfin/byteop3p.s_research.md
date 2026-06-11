# Research: sources/binutils-gdb/sim/testsuite/bfin/byteop3p.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/byteop3p.s`
Purpose: Exhaustive `BYTEOP3P` test across selectors and `(LO|HI)` plus optional `(R)` modifiers. Key items: `test_byteop3p` macro, several different source data regimes, and all selector combinations. Integration role: packed-byte/shuffle instruction coverage. Risks/study notes: especially useful because later blocks include nontrivial source patterns, not just all-ones/all-zeros.
