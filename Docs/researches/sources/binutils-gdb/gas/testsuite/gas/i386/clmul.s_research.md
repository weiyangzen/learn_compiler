# Research: sources/binutils-gdb/gas/testsuite/gas/i386/clmul.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/clmul.s`
Purpose: positive PCLMUL test using both explicit `pclmulqdq` immediates and mnemonic aliases. It covers memory/register forms in AT&T and Intel syntax; the aliases `pclmullqlqdq`, `pclmulhqlqdq`, `pclmullqhqdq`, and `pclmulhqhqdq` are especially important because they map to immediate constants. Risk is alias-to-immediate translation.
