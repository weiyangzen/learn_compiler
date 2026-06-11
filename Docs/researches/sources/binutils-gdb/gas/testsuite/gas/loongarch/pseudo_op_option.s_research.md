# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/pseudo_op_option.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/pseudo_op_option.s`
Purpose: tests `.option push/pop` and relax/norelax state nesting. Important symbols/config: repeated `la.pcrel $a0,x` around nested `.option push`, `.option norelax`, `.option relax`, `.option pop`. Dependencies/integration: checks assembler option-stack scoping. Risks/study notes: state restoration order is the whole behavior under test.
