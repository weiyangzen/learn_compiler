# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/high-1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/high-1.s`
Purpose: tests `high` vs `shigh` relocation splitting. Important symbols/config: `seth`/`or3` around `foo+0x10000` and fixed constants like `0x12348765`, `0x87654321`. Dependencies/integration: checks signed-high relocation semantics in the assembler. Risks/study notes: the contrast between `high` and `shigh` on the same low half is the key lesson.
