# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/double_quotation_marks.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/double_quotation_marks.s`
Purpose: checks whether branch targets quoted as strings are parsed or rejected consistently. Important symbols/config: `b ".L1"` and `beq ... ".L1"`. Dependencies/integration: targets operand parser handling of symbol-vs-string tokens. Risks/study notes: useful for diagnostic robustness and MRI-compat style corner cases.
