# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/check_bstrins-pick.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/check_bstrins-pick.s`
Purpose: validates accepted boundary operands for `bstrins.*`/`bstrpick.*`. Important symbols/config: `.w`/`.d` forms with `(8,8)` and `(8,0)`. Dependencies/integration: checks bit-position operand ordering and range rules in the assembler. Risks/study notes: pair this mentally with `illegal-operand.s`, which hits the rejected cases.
