# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-loclists-pie.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-loclists-pie.S`
Hand-authored split-DWARF/PIE assembly derived from a tiny `init`/`main` C program; the real payload is the DWARF, not the code. Important symbols are `.debug_info.dwo`/skeleton `.debug_info`, `.debug_addr`, and `.debug_loc.dwo` location lists `LLST0`/`LLST1`, which model `argc`/`argv` moving from registers to entry-value expressions under PIE address indexing. It integrates as a debugger regression for fission + loclists + address-indexed low PCs; main risk is brittleness around exact DWARF4 GNU split-DWARF encodings and manual address indices.
