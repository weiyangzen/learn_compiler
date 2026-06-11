# Research: sources/binutils-gdb/gas/testsuite/gas/d30v/label-debug.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d30v/label-debug.s`
Purpose: label-alignment test under debug assembly; comments say labels should land on 8-byte boundaries. The sequence `bra.s/tx _abc || nop` plus an inserted `.word` stresses bundle alignment. Integration role: label placement with debug-induced serialization.
