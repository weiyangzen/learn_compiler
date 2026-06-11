# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/regs.pl

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/regs.pl`
Purpose: generator for exhaustive register-name coverage across integer, stacked aliases, FP, predicate, branch, application, control, and indirect register files. Important symbols/config: loops over numeric ranges, `.regstk` reconfiguration for `in*/out*/loc*`, reserved-register tables for `ar*`/`cr*`, and named-register arrays. Integration role: emits `regs.s`, encoding what GAS should accept or comment out as reserved. Risks/study notes: reserved tables are manual and architecture-specific; drift there would misstate assembler policy.
