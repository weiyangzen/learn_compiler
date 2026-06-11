# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/psn.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/psn.s`
Purpose: dense test of IA-64 data-hint-numbered forms (`d0`..`d7`), `lfetch.count`, `tf.*`, `dahr` registers, and store/load hint variants across many sizes and suffixes. Dependencies/integration: pushes rarely used suffix namespaces and indexed special-register syntax like `dahr[r5]`. Risks/study notes: this file is coverage-heavy and somewhat irregular; good for parser breadth, but hard to audit manually because repeated families mix valid edge immediates and bundle syntax.
