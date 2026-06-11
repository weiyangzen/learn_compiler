# Research: sources/binutils-gdb/gas/testsuite/gas/mips/lui-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui-1.s`
Purpose: negative test for early `lui` diagnostics with obviously invalid immediates and operand classes. Important cases are out-of-range constants, huge constants, and register-valued expressions like `$3`/`($3)`; risk is diagnostic timing and message specificity.
