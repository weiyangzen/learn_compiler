# Research: sources/bpf-next/arch/s390/include/asm/nospec-branch.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/nospec-branch.h`
Branch speculation control interface. It exposes `nospec_disable`, `nobp`, helpers to decide whether no-branch-prediction is enabled (`test_facility(82)` gated), initialization/revert hooks, and declarations for indirect-branch trampolines `__s390_indirect_jump_r1`..`r15`. Integration is with expoline/thunk assembly and facility detection; risk is config/runtime interaction between compiler-generated expolines and `nospec_disable`.
