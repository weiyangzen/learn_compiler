# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_32.s`
Purpose: LA32 macro-expansion counterpart. Important symbols/config: same address/TLS macro family, but only 32-bit literal macros. Dependencies/integration: ensures width-specific macro lowering and operand acceptance. Risks/study notes: compare with the 64-bit variant for missing `li.d` and different expansion constraints.
