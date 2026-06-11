# Research: sources/binutils-gdb/gas/testsuite/gas/epiphany/badrelax.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/badrelax.s`
Purpose: regression/negative test for branch relaxation interacting with an arithmetic expression relocation (`1b-xxx`). Symbols/config: label `xxx`, local label `1`, and `bl` followed by `sub r0,r0,1b-xxx`. Dependencies/integration: exercises expression folding and reloc classification after a relaxable branch. Risks/study: the interesting part is that the subtract immediate references a local span, not the branch itself.
