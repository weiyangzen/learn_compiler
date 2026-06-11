# Research: sources/binutils-gdb/gas/testsuite/gas/i386/dwarf5-line-3.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/dwarf5-line-3.s`
Purpose: preprocessed-source line mapping test using `#line` markers with special filenames like `<built-in>` and `<command-line>`. The actual body is tiny (`lbasename: .nop`); integration role is how GAS synthesizes line info from CPP markers under DWARF5-style workflows. Study note: this tests basename/path handling more than instruction encoding.
