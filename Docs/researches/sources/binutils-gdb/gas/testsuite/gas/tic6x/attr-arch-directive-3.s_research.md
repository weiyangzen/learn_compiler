# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-3.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-3.s`
Purpose: tests post-instruction `.arch` merge behavior rather than override behavior. A `nop` is followed by `.arch c67x` and `.arch c64x+`, implying cumulative capability tracking. Risk is merge semantics and emitted ABI attribute selection.
