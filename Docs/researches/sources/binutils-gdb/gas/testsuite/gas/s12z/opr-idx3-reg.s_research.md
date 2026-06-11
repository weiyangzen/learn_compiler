# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/opr-idx3-reg.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-idx3-reg.s`
Purpose: positive coverage for 24-bit index/direct forms with raw constants. Symbols/config: label `L1`; `ld y,[0x112233,x]`, `neg.l [0x117766]`, `mov.b #-102,0x11bbcc`. Dependencies/integration: large-address parsing across different instruction families. Risks/study: compact multi-op regression.
