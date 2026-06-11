# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-type-unit-locexpr.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-type-unit-locexpr.c`
A tiny data carrier for a newer testcase: global `unsigned char buf[] = { 0x11, 0x22, 0x22, 0x11 }` plus trivial `main`. The interesting part is the byte pattern, likely consumed by external DWARF that interprets it via location expressions/type units; risk is that there is no semantic self-check in the source itself.
