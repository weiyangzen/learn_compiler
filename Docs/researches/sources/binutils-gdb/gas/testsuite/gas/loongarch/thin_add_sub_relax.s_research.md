# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/thin_add_sub_relax.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/thin_add_sub_relax.s`
Purpose: same label-difference scenarios but under relaxation-friendly expectations. Important symbols/config: similar multi-section layout, with some cases intentionally becoming add/sub pairs instead of PC-relative or none. Dependencies/integration: verifies relax changes relocation strategy. Risks/study notes: compare line-for-line with the `norelax` variant.
