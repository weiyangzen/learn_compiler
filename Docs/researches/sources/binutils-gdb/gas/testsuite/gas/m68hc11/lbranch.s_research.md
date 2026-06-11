# Research: sources/binutils-gdb/gas/testsuite/gas/m68hc11/lbranch.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68hc11/lbranch.s`
Purpose: tests HC11 long-branch pseudo-switching/rewrite behavior. Important symbols/config: `jbra`, `jbsr`, `jbne`, `jbeq`, etc., with comments describing rewrites into `jmp/jsr` or inverted branch plus jump, plus `.page0` data. Dependencies/integration: validates assembler branch expansion when targets exceed short range or are external. Risks/study notes: the comments are the specification here.
