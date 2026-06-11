# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/pseudo_op_option_fail.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/pseudo_op_option_fail.s`
Purpose: negative test for invalid `.option pop` without matching push. Important symbols/config: only `.option pop`. Dependencies/integration: validates option-stack underflow diagnostics. Risks/study notes: purely parser/state error handling.
