# Research: sources/binutils-gdb/sim/testsuite/arm/iwmmxt/testutils.inc

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/arm/iwmmxt/testutils.inc`
Purpose: ARM/iWMMXt test harness macros for simulator tests using Angel monitor SWIs. Key items: literal-loading helpers `mvi_h_gr`/`mvaddr_h_gr`, `start`, `pass`, `fail`, `exit`, and CPSR condition helpers `mvi_h_cnvz`/`test_h_cnvz`. Integration role: shared execution and assertion substrate for ARM-family tests in this subtree. Risks/study notes: comments note condition-code clobbering and portability concerns; many macros assume specific pass/fail string sizes and monitor behavior.
