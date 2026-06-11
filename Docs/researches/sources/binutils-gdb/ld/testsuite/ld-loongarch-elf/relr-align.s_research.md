# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-align.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-align.s`
Purpose: DT_RELR packing test across many alignment patterns. Important symbols/config: `_start`/`foo`, aligned and unaligned clusters like `double_*`, `single_*`, and large `big` block with sparse relocatable entries. Integration/risk/study: the layout is engineered to probe bitmap grouping boundaries and transitions between literal and packed RELR forms.
