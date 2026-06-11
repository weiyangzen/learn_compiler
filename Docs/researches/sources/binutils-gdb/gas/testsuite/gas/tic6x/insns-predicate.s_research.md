# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-predicate.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-predicate.s`
Purpose: positive predicate-syntax coverage for all `A0/A1/A2/B0/B1/B2` registers in both uppercase/lowercase and negated forms. The same `abs` instruction is repeated to isolate predicate parsing/canonicalization. Integration role is predicate lexer/parser coverage; risk is case handling and legal predicate register set.
