# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/reg-err.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/reg-err.s`
Purpose: negative test for illegal register uses and combinations. Dependencies/integration: checks register-class validation for zero register writes, post-increment restrictions, predicate outputs, FP move/load legality, and paired FP load constraints (`ldfps f31, f32`). Risks/study notes: each line seems crafted to trip a different rule, so diagnostic precision matters more than assembly flow.
