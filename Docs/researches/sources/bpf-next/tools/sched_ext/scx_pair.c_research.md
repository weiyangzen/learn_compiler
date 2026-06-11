# Research: sources/bpf-next/tools/sched_ext/scx_pair.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_pair.c`
Userspace setup for `scx_pair`. It computes CPU pairings from a stride, validates even CPU count and non-self-pairing, resizes rodata arrays, fills `pair_cpu`, `pair_id`, and `in_pair_idx`, then loads the scheduler and manually populates the outer `cgrp_q_arr` array-of-maps with thousands of queue inner maps before attachment. Integration is notable because userspace must provision map-of-map contents that BPF cannot populate dynamically here. Risk: initialization cost scales with `MAX_CGRPS`, stride validation catches some but not all pathological topologies, and interruption during inner-map population is only loosely handled.
