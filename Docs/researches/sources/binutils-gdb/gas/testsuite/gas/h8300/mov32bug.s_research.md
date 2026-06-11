# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/mov32bug.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/mov32bug.s`
Purpose: regression for large signed expression handling in `mov.l` immediate assembly. Symbols/config: `.h8300h`; global `_a`; instruction `mov.l #_a-2000000000,er2`. Dependencies/integration: exercises expression range/relocation handling for long immediates. Risks/study: intentionally pathological constant arithmetic.
