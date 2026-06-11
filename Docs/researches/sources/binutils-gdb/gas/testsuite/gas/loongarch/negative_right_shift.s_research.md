# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/negative_right_shift.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/negative_right_shift.s`
Purpose: expression-evaluation corner case for negative shifts in directives and immediates. Important symbols/config: directives using `-1>>62`/`-1>>63`, instructions using `-1<<1`, then a second block expected to warn on `-1>>63`. Dependencies/integration: checks signed constant folding and warning policy. Risks/study notes: this is about assembler arithmetic semantics, not LoongArch itself.
