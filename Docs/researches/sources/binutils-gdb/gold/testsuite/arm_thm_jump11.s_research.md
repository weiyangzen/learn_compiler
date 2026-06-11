# Research: sources/binutils-gdb/gold/testsuite/arm_thm_jump11.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_thm_jump11.s`
Thumb `b.n` range-edge test with backward and forward targets in split sections and carefully chosen padding. The typo `.type _backword_target` is visible, but the actual symbol label is `_backward_target`; this is mainly a relocation-range layout input.
