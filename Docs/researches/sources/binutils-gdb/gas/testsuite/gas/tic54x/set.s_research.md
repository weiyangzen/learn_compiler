# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/set.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/set.s`
Purpose: checks `.set` and `.equ` equivalence for absolute and symbol-relative definitions. Symbols `AUX_R1`, `INDEX`, `LABEL`, `SYMTAB`, and `NSYMS` are used both in expressions and emitted data/instructions. Integration role is symbol-table/evaluator coverage; risk is only absolute-vs-relocatable classification.
