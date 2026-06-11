# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-base.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-base.s`
32-bit version of the baseline Mach-O symbol corpus, identical in structure to the 64-bit file but using `.long` instead of `.quad`. It provides predictable locals/globals/commons across multiple sections. Integration role is baseline symbol-table generation for downstream include-based tests.
