# Research: sources/binutils-gdb/sim/testsuite/arm/testutils.inc

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/arm/testutils.inc`
Purpose: Same general ARM test harness as the iWMMXt variant. Key items: startup labels, Angel ROM monitor SWIs, `test_h_gr`, and CPSR flag helper macros. Integration role: baseline support layer for ARM simulator assembly tests. Risks/study notes: macro side effects on condition codes are explicitly called out; consumers must treat `r0`-`r3` as clobbered.
