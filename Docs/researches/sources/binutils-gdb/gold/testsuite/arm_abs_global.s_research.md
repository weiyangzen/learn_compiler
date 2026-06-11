# Research: sources/binutils-gdb/gold/testsuite/arm_abs_global.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_abs_global.s`
ARM/Thumb assembly that references external globals/functions via `movt/movw` and `.word` entries, with `_arm_test`, `_thumb_test`, and `_data_test`. It is designed to force absolute relocations against shared-library symbols so gold must decide between `R_ARM_JUMP_SLOT` and `R_ARM_ABS32`; study the ARM vs Thumb relocation sites.
