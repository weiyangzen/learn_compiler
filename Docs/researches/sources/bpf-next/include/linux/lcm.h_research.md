# Research: sources/bpf-next/include/linux/lcm.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/lcm.h`
Declares pure math helpers `lcm()` and `lcm_not_zero()` with `__attribute_const__`. It is a tiny utility header with no state or policy.

Integration role is shared arithmetic support; any overflow or zero-handling semantics live in implementation, not here.
