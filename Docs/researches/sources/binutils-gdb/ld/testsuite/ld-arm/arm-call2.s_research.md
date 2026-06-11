# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-call2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-call2.s`
Definition side for the interworking matrix: ARM function `arm` and Thumb functions `t1`, `t2`, `t5`, with nested calls and `blx _start`. Integration role is cross-state symbol resolution and stub insertion coverage. Risk/study: includes both local Thumb calls and calls back into ARM state.
