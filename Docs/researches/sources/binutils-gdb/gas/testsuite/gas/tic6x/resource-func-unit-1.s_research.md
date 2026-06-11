# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/resource-func-unit-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/resource-func-unit-1.s`
Purpose: tests execute-packet functional-unit conflicts by placing multiple `.L1` instructions in one packet with predicates and `nop`s. Integration role is packet resource scheduling validation. Risk is whether predicated instructions still count against unit availability.
