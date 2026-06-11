# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-4.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/attr-arch-directive-4.s`
Purpose: validates that `.c6xabi_attribute 4, 1` overrides a later `.arch c674x`. The file is a minimal attribute-precedence test with no instructions. Integration role is ABI metadata precedence coverage; risk is symbolic-vs-numeric attribute handling.
