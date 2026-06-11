# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990.s`
Purpose: positive opcode inventory for z990 long-displacement and related additions. Symbols/config: `foo`; many `...y` forms with `-524288` displacements, plus new system ops. Dependencies/integration: long-displacement encoding and machine gating. Risks/study: boundary-heavy because many displacements sit at the signed minimum.
