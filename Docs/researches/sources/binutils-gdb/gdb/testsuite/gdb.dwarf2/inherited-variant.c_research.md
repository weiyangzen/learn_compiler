# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/inherited-variant.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/inherited-variant.c`
Data-only testcase with byte arrays `bufy` and `bufn` holding `{1,1}` and `{0,0}`. The arrays likely back externally constructed variant-part/inheritance DWARF, so the study note is that the meaning is entirely in how debug info interprets these bytes, not in the C program.
