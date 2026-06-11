# Research: sources/binutils-gdb/gas/testsuite/gas/score/addi.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/addi.s`
Purpose: S+core relaxation testcase for `addi.c` versus compressed `addei!`/`subei!`. Symbols/config: macro `tran1632` emits aligned pairs and comments describe transform conditions (`r0-r15`, power-of-two immediates). Dependencies/integration: assembler relaxation/compression pass and register/immediate eligibility logic. Risks/study: comments are the key specification here.
