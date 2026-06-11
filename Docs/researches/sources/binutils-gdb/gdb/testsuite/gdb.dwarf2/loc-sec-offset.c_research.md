# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/loc-sec-offset.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/loc-sec-offset.c`
Two static functions `func1`/`func2` each publish asm labels, and `main` calls both. This is a plain code carrier for a location-section-offset test; the function labels are the important integration points for external loclist/range references.
