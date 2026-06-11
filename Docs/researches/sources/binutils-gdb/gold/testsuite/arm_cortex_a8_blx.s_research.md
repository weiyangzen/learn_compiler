# Research: sources/binutils-gdb/gold/testsuite/arm_cortex_a8_blx.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_blx.s`
Tests `blx _func` from Thumb to ARM state, and explicitly switches to `.arm` before the stub table so disassembly prints veneers in the intended mode. The comment about missing mapping symbols is important study context for why the file shape looks odd.
