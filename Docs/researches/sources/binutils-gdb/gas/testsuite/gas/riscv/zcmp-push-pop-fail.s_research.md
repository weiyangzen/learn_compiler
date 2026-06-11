# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop-fail.s`
Purpose: negative testcase for rejecting invalid `Zcmp` push/pop register lists and stack immediates. Symbols/config: `target`; comments split failures into `reg_list` and `spimm`, covering `cm.push`, `cm.pop`, `cm.popret`, `cm.popretz`. Dependencies/integration: assembler must diagnose illegal callee-save sets and disallowed frame sizes. Risks/study: especially useful for constraint documentation because the bad cases are hand-picked boundary violations.
