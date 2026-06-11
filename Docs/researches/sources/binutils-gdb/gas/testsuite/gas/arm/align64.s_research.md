# Research: sources/binutils-gdb/gas/testsuite/gas/arm/align64.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/align64.s`
Purpose: `.p2align` with max-skip parameter `63`. Important symbols/config: Thumb then ARM code, `.p2align 6,,63`. Dependencies: alignment directive’s optional fill/max-skip semantics. Integration role: tests boundary behavior when requested alignment may require large padding. Risks/study: whether alignment happens depends on max-skip rule.
