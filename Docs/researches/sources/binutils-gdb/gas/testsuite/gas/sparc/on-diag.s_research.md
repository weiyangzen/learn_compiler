# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/on-diag.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/on-diag.s`
Purpose: negative diagnostics for `onadd/onsub/onmul/ondiv`. Important symbols/config: invalid source/destination FP register selections (`%f1`, `%f17`, etc.). Dependencies/integration: even/double-register and operand-class checking for ON instructions. Risks/study notes: register numbering constraints are the central check.
