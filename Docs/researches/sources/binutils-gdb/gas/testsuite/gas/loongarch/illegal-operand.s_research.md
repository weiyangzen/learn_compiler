# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/illegal-operand.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/illegal-operand.s`
Purpose: negative operand-validation suite. Important symbols/config: illegal AMO operand aliasing, rejected `bstr(ins|pick)` bounds, and invalid `csrxchg`/`gcsrxchg` combinations. Dependencies/integration: checks front-end semantic validation beyond pure syntax acceptance. Risks/study notes: the repeated swapped-register forms show the assembler enforces operand relationship constraints, not just types.
