# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/slotcount.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/slotcount.s`
Purpose: tests `@slotcount(...)` expression evaluation across labels positioned at different bundle slots. Dependencies/integration: combines explicit slot labels `[.L*:]`, bundle boundaries, and data emission into `.slot_test*` sections. Risks/study notes: comments document expected slot counts, making this one of the few visible files with embedded expected semantics.
