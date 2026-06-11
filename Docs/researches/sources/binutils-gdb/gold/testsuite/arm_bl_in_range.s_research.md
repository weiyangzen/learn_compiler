# Research: sources/binutils-gdb/gold/testsuite/arm_bl_in_range.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_bl_in_range.s`
Constructs ARM `bl` calls whose forward and backward targets are just within branch range, using `.space` padding and split sections `.text.pre`/`.text.post`. It is a pure layout-sensitive input; study the deliberate padding and section placement rather than the trivial `bx lr` bodies.
