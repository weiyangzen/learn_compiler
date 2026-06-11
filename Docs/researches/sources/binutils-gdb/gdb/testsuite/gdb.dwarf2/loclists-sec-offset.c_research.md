# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/loclists-sec-offset.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/loclists-sec-offset.c`
Expanded version of the same pattern with six labeled static functions before `main`. Its role is to create enough distinct address ranges for a section-offset-based loclists testcase; risk is only that address ordering must stay stable enough for the companion DWARF-side expectations.
