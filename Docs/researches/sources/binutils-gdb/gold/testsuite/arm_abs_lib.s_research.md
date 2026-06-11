# Research: sources/binutils-gdb/gold/testsuite/arm_abs_lib.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_abs_lib.s`
Shared-library side for the absolute-relocation test, exporting ARM and Thumb functions plus common symbol `_abs32_global`. Important symbols are `_movt_abs_global`, `_movw_abs_global`, `_thm_*`, `_abs32_global_plt`, and `_abs32_global`; it exists solely to give the linker external targets with differing semantics.
