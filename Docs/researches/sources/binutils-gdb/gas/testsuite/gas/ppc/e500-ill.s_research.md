# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/e500-ill.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/e500-ill.s`
Purpose: negative test for instructions illegal on e500. Symbols/config: `eciwx`, `ecowx`, `mfapidi`, DCR ops, `tlbia/tlbie`. Integration role: ensures CPU feature gating rejects disallowed instructions. Risks/study: useful counterpart to positive `e500.s`.
