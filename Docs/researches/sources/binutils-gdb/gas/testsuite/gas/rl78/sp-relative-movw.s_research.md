# Research: sources/binutils-gdb/gas/testsuite/gas/rl78/sp-relative-movw.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/rl78/sp-relative-movw.s`
Purpose: RL78 coverage for `movw` involving `sp` and absolute words. Symbols/config: no labels; tests `movw sp,#imm`, transfers between `sp` and `ax/hl/bc/de`, and absolute `!0xffff8`. Dependencies/integration: ensures `sp` is accepted as both source and destination where legal. Risks/study: good operand-class regression file.
