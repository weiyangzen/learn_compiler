# Research: sources/binutils-gdb/gas/testsuite/gas/lns/lns-duplicate.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lns/lns-duplicate.s`
Purpose: checks label-marking behavior with duplicated location changes. Important symbols/config: `.loc_mark_labels 1`, two `.loc`s, then `.Llabel:`. Dependencies/integration: ensures GAS attaches a line marker to a label only once or in the intended place. Risks/study notes: extremely small, so the interaction between `.loc_mark_labels` and adjacent `.loc` directives is the key.
