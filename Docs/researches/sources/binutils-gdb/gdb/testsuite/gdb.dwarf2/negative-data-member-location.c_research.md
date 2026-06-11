# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/negative-data-member-location.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/negative-data-member-location.c`
Defines `struct the_struct { char x[4]; }` and initializes global `s` with bytes `0x11 0x22 0x22 0x11`. The use of `char[4]` rather than `int` is explicitly to avoid target `sizeof(int)` assumptions, making this a portable backing object for tests involving negative `DW_AT_data_member_location` or unusual member interpretation.
