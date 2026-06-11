# Research: sources/binutils-gdb/gas/testsuite/gas/cris/brokw-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-1.s`
Purpose: “broken-word” test for a single `.word sym1 - sym2` that should trigger secondary jump-table handling when the destination is far away. Symbols `sym1`, `sym2`, `next_label` and the comment describe the expected inserted branch/jump scaffold. Integration role: exercises assembler rewriting of word-sized switch-table offsets.
