# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-undef.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-undef.s`
Purpose: same branch-expression pattern as above, but with undefined `loop`, likely to check relocation/error behavior. Symbols/config: no `loop` definition. Dependencies/integration: unresolved-symbol handling with added constants on branch-like operands. Risks/study: diagnostic/relocation precedence test.
