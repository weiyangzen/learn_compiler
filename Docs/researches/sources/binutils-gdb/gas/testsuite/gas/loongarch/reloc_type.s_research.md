# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/reloc_type.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/reloc_type.s`
Purpose: negative test for unsupported/unknown relocation operator syntax. Important symbols/config: `addi.d $a0,$a1,%reloc(x)`. Dependencies/integration: forces relocation-name validation. Risks/study notes: only one line because the parser failure is the test.
