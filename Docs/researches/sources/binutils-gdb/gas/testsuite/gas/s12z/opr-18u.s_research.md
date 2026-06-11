# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/opr-18u.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-18u.s`
Purpose: regression for 18-bit unsigned operand addressing limits with register offsets. Symbols/config: repeated `sub d7,(disp,Dn)` near the `262143/262144/262145` boundary. Dependencies/integration: expression range classification for this addressing mode. Risks/study: clearly boundary-driven.
