# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z9-ec.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z9-ec.s`
Purpose: positive opcode inventory for z9-EC floating-point and decimal extensions plus a few system ops. Symbols/config: `foo`; many extended FP register ops and a final `bcr` inserted for alignment reasons per comment. Dependencies/integration: machine-level gating and exact data/alignment handling. Risks/study: comment about alignment makes it partly an object-layout regression.
