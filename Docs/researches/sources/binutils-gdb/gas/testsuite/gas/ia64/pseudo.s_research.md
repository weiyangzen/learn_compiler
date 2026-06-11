# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/pseudo.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/pseudo.s`
Purpose: verifies shorthand IA-64 pseudo-op forms where destination or extra operands are omitted from full encodings. Dependencies/integration: GAS must expand simplified `alloc`, `cmp*`, `cmpxchg*`, `fclass`, `fcmp`, `ld16`, `mov pr`, `st16`, `tbit`, `tnat`, and SDM 2.2 `tf.nz` spellings into valid canonical forms. Risks/study notes: this is alias-resolution coverage; operand defaults are the critical behavior.
