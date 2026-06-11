# Research: sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b.s`
Thumb `b.w` test case on `.cpu cortex-a8`, with spacing that places `_test` near a hazard boundary and aligns the stub table predictably. It exists to provoke the A8 workaround for an unconditional branch; study the `.space 2042` and late `.align 12`.
