# Research: sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr5.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/allinsn_gr5.s`
Purpose: Visium GR5 opcode coverage, extending baseline with floating-point instructions. Important symbols: same core blocks as `allinsn_def.s` plus `fpinst`, `fpuread`, `fabs/fadd/.../fcmpe`. Dependencies/integration: validates `-mtune=gr5`-level instruction acceptance and FP register syntax. Risks/study: useful for separating baseline integer ISA support from GR5 FP additions.
