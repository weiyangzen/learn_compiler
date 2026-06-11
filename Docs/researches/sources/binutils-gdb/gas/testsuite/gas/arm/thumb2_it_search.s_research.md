# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_search.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_search.s`
Contains `nop.w`, a raw `.long 0xbf080000`, and another `nop.w` in Thumb mode. This is a search/recognition fixture for IT encodings embedded as data, guarding against false interpretation during scanning/relaxation.
