# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/rel32-err.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/rel32-err.s`
Purpose: negative test for unsupported exported small-width relocations between sections. Important symbols/config: `.2byte bar - .` and `.byte bar - .` in `.text2`, with dg-errors about reloc types 11 and 7. Dependencies/integration: checks that GAS refuses relocations the backend cannot export. Risks/study notes: width matters more than the symbols.
