# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-compdir-oldgcc.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-compdir-oldgcc.S`
This file synthesizes two tiny CUs, `gcc42` and `gcc43`, to model older GCC producer strings and path handling without `DW_AT_comp_dir`. Important symbols are the `SYMBOL` macro for platform prefixes, `.debug_info` CUs with `DW_AT_name` carrying absolute-looking source paths, and separate `.debug_line` programs for each CU. It integrates as a targeted compdir/filename interpretation test, especially around old compiler heuristics. Risk is almost entirely in manual DWARF v2 layout and duplicated CU structure, which is good study material for “producer-sensitive” debugger behavior.
