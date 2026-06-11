# Research: sources/binutils-gdb/gold/testsuite/plugin_layout_with_alignment.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_layout_with_alignment.c`
Purpose: emits `.rodata`, `.data`, and `.bss` items with varied sizes and alignments for plugin reordering. Important symbols are `rodata_item1-4`, `rwdata_item1-4`, and `bss_item1-4`; integration is to feed `plugin_section_alignment.cc`, which sorts sections by flavor/alignment/size. Study note: section names encode both order bucket and nominal alignment.
