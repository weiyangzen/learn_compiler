# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/thin_add_sub_norelax.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/thin_add_sub_norelax.s`
Purpose: tests relocation thinning when relaxation is not meant to create PC-relative folding. Important symbols/config: multi-section `.4byte`/`.8byte` label differences annotated as `32_pcrel`, `64_pcrel`, `add32+sub32`, `add64+sub64`, and `no relocation`. Dependencies/integration: complements `thin_add_sub_relax.s` by setting the non-relaxed expectation baseline. Risks/study notes: comments are the spec; code is just relocation scaffolding.
