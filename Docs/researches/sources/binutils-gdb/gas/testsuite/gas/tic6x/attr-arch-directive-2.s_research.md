# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-2.s`
Purpose: checks that `.arch` still overrides before code appears, but no longer does so after instructions have been seen. `f:` contains one `nop`, then `.arch c64x+` follows earlier `c67x`/`c62x`. Integration role is attribute-freeze timing; risk is when gas considers architecture committed.
