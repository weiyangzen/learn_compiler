# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-err.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/unwind-err.s`
Purpose: broader negative test for misplaced or malformed unwind directives both outside and inside procedures. Dependencies/integration: covers `.endp`, `.personality`, `.unwentry`, `.handlerdata`, `.prologue`/`.body` ordering, save/spill directives, and late prologue/body markers. Risks/study notes: this file is about state-machine errors in directive sequencing, not operand ranges alone.
