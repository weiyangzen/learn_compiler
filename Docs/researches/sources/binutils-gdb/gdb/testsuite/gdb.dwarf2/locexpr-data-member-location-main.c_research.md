# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location-main.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location-main.c`
Main program for the same test, including the shared header, calling `bar(foo())`, and storing the result in `B *v1`. Dependencies are explicit on the header and the library TU; study note: the value flow exists mainly so the debugger can inspect member-location-expression behavior through a real pointer chain.
