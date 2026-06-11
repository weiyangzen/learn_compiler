# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_expr.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_expr.s`
Purpose: expression-precedence test inside an instruction immediate. Important symbols/config: `addi.d $a0,$a1,(8 >> 2 + 1)`. Dependencies/integration: validates assembler expression parsing order before encoding. Risks/study notes: this is specifically about precedence/associativity, not range.
