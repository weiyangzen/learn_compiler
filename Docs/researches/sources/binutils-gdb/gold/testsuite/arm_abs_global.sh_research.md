# Research: sources/binutils-gdb/gold/testsuite/arm_abs_global.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_abs_global.sh`
Checks that symbols referenced from `arm_abs_global.s` get the expected relocation kinds, especially PLT-producing `R_ARM_JUMP_SLOT` for function-like references. It integrates with `arm_abs_lib.s` and a generated `arm_abs_global.stdout`; the main risk is reliance on exact relocation naming in tool output.
