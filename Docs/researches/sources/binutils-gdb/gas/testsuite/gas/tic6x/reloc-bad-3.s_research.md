# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-3.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-3.s`
Purpose: negative test for relocation overflow and divisibility constraints, especially for symbol differences used as byte/halfword/word offsets and addends. Carefully spaced labels like `b0/b127/.../w32768` manufacture boundary values. Integration role is range-checking and scale-factor validation; risk is exact signed-limit handling and whether constant vs relocatable expressions follow different rules.
