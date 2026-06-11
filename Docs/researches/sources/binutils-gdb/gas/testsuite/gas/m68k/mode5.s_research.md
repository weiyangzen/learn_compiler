# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mode5.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mode5.s`
Regression for optimizing mode-5 addressing with zero displacement into mode-2 style encoding, using `move.l` and `movem.l` examples like `0(%a3)` and `0(%a6)`. It depends on the assembler’s addressing-mode canonicalization and emit-time shortening. Study note: `.p2align 4` likely stabilizes layout for expected encodings.
