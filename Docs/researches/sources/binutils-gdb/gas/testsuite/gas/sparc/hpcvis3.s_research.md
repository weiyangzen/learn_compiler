# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/hpcvis3.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/hpcvis3.s`
Purpose: large positive corpus for HPC/VIS3 and related later-SPARC instructions. Important symbols/config: `ldx ... %efsr`, fused FP ops, addxc family, count/mask ops, SIMD shifts, `pdistn`, `movdtox/movxtod`, `xmulx`, floating compare ops, `flcmps/flcmpd`, `lzd`. Dependencies/integration: broad opcode-table and register-class coverage across several extension sets. Risks/study notes: breadth makes it good smoke coverage but weak for pinpointing a single regression.
