# Research: sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b_local.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b_local.s`
More complex local-section variant with `.text.0/.1/.2`, two local Thumb targets `.Lfunc1/.Lfunc2`, and two tests. It exercises the workaround on local branches across input sections; notable risk is a probable typo in `.size .Lfunc2,.-.Lfunc1`, which may itself be part of preserving historical assembler output.
