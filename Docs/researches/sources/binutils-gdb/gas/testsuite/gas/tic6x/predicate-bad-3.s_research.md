# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/predicate-bad-3.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/predicate-bad-3.s`
Purpose: negative corpus for instructions that syntactically exist but should not be predicable, including SPLOOP-family ops and several packed/M-unit instructions. Integration role is semantic validation beyond basic predicate parsing. Risk is keeping the non-predicable instruction list synchronized with architecture rules.
