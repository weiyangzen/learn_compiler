# Research: sources/binutils-gdb/gas/testsuite/gas/cris/brokw-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-2.s`
Purpose: same mechanism as `brokw-1.s`, but with two `.word` entries so ordering of synthesized secondary jump-table jumps matters. Symbols `sym1`, `sym3`, and `sym2` model a two-case switch table. Study note: good for verifying stable emission order of jump-table thunks.
