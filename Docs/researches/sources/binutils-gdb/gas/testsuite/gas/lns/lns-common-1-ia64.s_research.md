# Research: sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-ia64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-ia64.s`
Purpose: IA-64 flavored baseline test for common `.loc` options. Important symbols/config: `.explicit`, bundle syntax `{ .mii; ... ;; }`, and `.loc` flags `prologue_end`, `epilogue_begin`, `isa`, `basic_block`, `is_stmt`, `discriminator`. Dependencies/integration: validates line-table directive parsing independent of target, but on IA-64 bundle text. Risks/study notes: useful as the architecture-specific control for comparing emitted DWARF line states across targets.
