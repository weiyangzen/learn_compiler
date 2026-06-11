# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a-fp.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a-fp.s`
Purpose: negative coverage for SH4A floating-point opcodes `fpchg`, `fsrra`, and `fsca`. Important symbols/config: expected errors for excess operands, missing operands, and wrong register classes (`fpul`, `dr`, `fr`). Dependencies/integration: tests operand-count and operand-type validation in SH4A FP parsing. Risks/study notes: useful because these opcodes have unusual operand shapes compared with classic SH FP ops.
