# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/xdata.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/xdata.s`
Purpose: tests target-specific `.xdata*`, `.xreal*`, and `.xstring*` directives with unusual section names and quoted operands. Dependencies/integration: relies on prior `.section` declarations using names that are awkward as normal operands, then feeds those names back into target directives. Risks/study notes: mostly parser/section-name escaping coverage; `@iplt(_start)` in `.xdata16` adds relocation handling to the mix.
