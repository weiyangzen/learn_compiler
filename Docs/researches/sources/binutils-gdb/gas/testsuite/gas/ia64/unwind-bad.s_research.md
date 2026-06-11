# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-bad.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-bad.s`
Purpose: negative unwind-directive test with invalid masks, offsets, register classes, and prologue forms. Dependencies/integration: stresses GAS validation for `.save.*`, `.spillreg*`, `.restore*`, `.prologue` shorthand, and simple/full unwind encodings. Risks/study notes: comments and operand choices show intentional out-of-range and wrong-register-class cases; diagnostic quality is the goal.
