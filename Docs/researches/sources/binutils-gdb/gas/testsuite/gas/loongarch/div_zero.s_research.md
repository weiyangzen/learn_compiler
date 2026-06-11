# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/div_zero.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/div_zero.s`
Purpose: expression-evaluation error test. Important symbols/config: `addi.w` with `2/0` and `addi.d` with `4%0`. Dependencies/integration: forces assembler-time arithmetic diagnostics before encoding. Risks/study notes: this is about constant folding and error reporting, not instruction ranges.
