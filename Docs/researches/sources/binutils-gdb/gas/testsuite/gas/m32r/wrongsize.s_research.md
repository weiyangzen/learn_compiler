# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/wrongsize.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/wrongsize.s`
Purpose: diagnostic test requiring 16-bit instructions in parallel/sequence slots. Important symbols/config: `cmpi ... -> ldi`, `||` combinations, with dg-errors “not a 16 bit instruction”. Dependencies/integration: checks size constraints in VLIW/packed forms. Risks/study notes: another hazard-analysis test where instruction width, not opcode legality, is primary.
