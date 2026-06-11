# Research: sources/binutils-gdb/gas/testsuite/gas/score/ls32ls16p.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/ls32ls16p.s`
Purpose: S+core relaxation testcase for “p” compressed load/store forms using `r2` and scaled offsets. Symbols/config: macros parameterized by shift to cover word/halfword/byte variants. Dependencies/integration: relaxation depends on base register fixed to `r2`, offset scaling, and 5-bit field constraints. Risks/study: comments give the encoding contract directly.
