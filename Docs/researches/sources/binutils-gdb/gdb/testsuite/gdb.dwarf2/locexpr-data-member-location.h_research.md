# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location.h

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/locexpr-data-member-location.h`
Defines aggregate types `A` and `B` and declares `foo`/`bar`. `B` nests `A`, which matters because the likely DWARF exercise is computing member offsets and nested field locations from expressions rather than constant offsets.
