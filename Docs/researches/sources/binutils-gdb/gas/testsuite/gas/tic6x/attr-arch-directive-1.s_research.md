# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-1.s`
Purpose: verifies that repeated `.arch` directives before any instructions let the later one override earlier architecture attributes. It uses `c67x` then `c62x` and emits no code. Integration role is object-attribute state testing; risk is pre-instruction override ordering.
