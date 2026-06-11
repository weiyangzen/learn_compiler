# Research: sources/binutils-gdb/gas/testsuite/gas/mips/lui.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui.s`
Purpose: positive `lui` test covering literals, local-label arithmetic, symbol differences, direct symbol references, forward/backward local labels, and `.eqv`-defined bounds. Important symbols are `foo/bar/baz/ext`, labels `0:`-`4:`, and `min/max`; risk is relocation choice for symbol-valued immediates and correct evaluation of local-label arithmetic.
