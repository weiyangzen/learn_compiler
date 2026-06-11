# Research: sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate-offset.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/xgate-offset.s`
Purpose: XGATE relocation test under `--xgate-ramoffset`. Important symbols/config: `ldw r1,#var`, `ldw r2,#var+0x106`. Integration/risk/study: both lines are about high/low carry correctness once a RAM offset is applied.
