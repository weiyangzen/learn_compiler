# Research: sources/binutils-gdb/sim/testsuite/bfin/lp0.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lp0.s`
Nested loop regression showing that coincidental loop ends are legal: an outer `LC0` loop and inner `LC1` loop both terminate at `out1`, producing `R1 == 9`. It depends only on `LSETUP`, loop counters, and `DBGA`. The integration role is loop-stack bookkeeping for shared end addresses; the main study note is that it is intentionally tiny but targets a non-obvious hardware-loop corner.
