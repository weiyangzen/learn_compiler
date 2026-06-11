# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/pc-rel-bad.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/pc-rel-bad.s`
Purpose: negative branch-range regression. Symbols/config: comments explain both `bne` should fail due to out-of-range destinations, with `.fill` controlling exact distances. Dependencies/integration: branch displacement calculation and range diagnostics. Risks/study: precise boundary engineering makes it a useful regression anchor.
