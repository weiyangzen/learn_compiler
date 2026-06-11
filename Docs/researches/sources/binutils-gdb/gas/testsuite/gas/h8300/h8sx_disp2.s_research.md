# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_disp2.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_disp2.s`
Purpose: H8SX displacement-size selection regression. Symbols/config: `.h8300sx`; `add.b/.w/.l #2,@(disp,er0)` with comments `L_2`, `L_16`, `L_32`, plus symbol `foo`. Dependencies/integration: tests whether displacement magnitude/alignment picks the correct short, 16-bit, or 32-bit encoding. Risks/study: the comments are the real oracle.
