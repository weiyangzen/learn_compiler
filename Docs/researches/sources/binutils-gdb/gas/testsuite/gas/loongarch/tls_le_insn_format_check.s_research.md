# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/tls_le_insn_format_check.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/tls_le_insn_format_check.s`
Purpose: negative format test for the special four-operand TLS LE `add.d` form. Important symbols/config: comment explains expected “no match insn” behavior for `add.d $a0,$a0,$a0,8`. Dependencies/integration: validates operand-shape enforcement for relocation-bearing `add.d`. Risks/study notes: the comment is essential because the line is otherwise syntactically plausible.
