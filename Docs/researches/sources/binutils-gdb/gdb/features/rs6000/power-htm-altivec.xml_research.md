# Research: sources/binutils-gdb/gdb/features/rs6000/power-htm-altivec.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-altivec.xml`
Checkpointed AltiVec registers for POWER8 Hardware Transactional Memory: `cvr0`-`cvr31`, `cvscr`, `cvrsave`, all `save-restore="no"`. It mirrors the normal AltiVec type structure but models transaction checkpoint state rather than live vector state. Risk is duplication/alias confusion with non-HTM vector regs; names and `save-restore` are the crucial differentiators.
