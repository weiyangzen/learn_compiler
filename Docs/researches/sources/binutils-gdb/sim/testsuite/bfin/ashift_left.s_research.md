# Research: sources/binutils-gdb/sim/testsuite/bfin/ashift_left.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/ashift_left.s`
Purpose: Minimal left arithmetic-shift smoke test. Key items: macro `test`, one case `2 >>> 1 (S)` expecting `1`, then `pass`. Integration role: probably a regression for a specific parser/encoding ambiguity. Risks/study notes: tiny scope; note that the comment says left ashift while the visible operator is `>>>`, so naming and notation are easy to misread.
