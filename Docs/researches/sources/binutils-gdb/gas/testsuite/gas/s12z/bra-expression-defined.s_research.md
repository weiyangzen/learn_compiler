# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-defined.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-defined.s`
Purpose: branch-expression regression where target label exists and addends are applied. Symbols/config: `loop` label; `bra`, `brclr.b`, and `tbne` jump to `loop+offset`. Dependencies/integration: tests relocatable expression handling in branch operands. Risks/study: useful contrast with the undefined-label variant.
