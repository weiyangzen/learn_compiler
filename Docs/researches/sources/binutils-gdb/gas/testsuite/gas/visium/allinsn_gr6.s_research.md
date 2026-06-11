# Research: sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr6.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr6.s`
Purpose: Visium GR6 opcode coverage, extending GR5 with newer compare and bit-manipulation forms. Important symbols: adds `fcmp/fcmpe` short forms, `bmd/bmi`, `wrtl/wrtu`, and slightly different branch sequencing. Dependencies/integration: targets GR6-specific parser/encoder behavior. Risks/study: compare with `gr5` to identify ISA deltas and special operand restrictions.
