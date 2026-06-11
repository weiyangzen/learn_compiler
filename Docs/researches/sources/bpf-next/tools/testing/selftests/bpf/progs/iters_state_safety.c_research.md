# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_state_safety.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_state_safety.c`
Purpose: verifies iterator stack-object lifetime rules and tamper resistance. It tests create/destroy, leaking refs, destroy/next before init, direct and helper-based overwrites of iterator storage, double create/destroy, post-destroy use, reading opaque iterator slots, and a branch-pruning bug where generic spills must not be conflated with iterator state. Study note: the core invariant is that iterator stack memory is opaque, stateful, and not reusable as arbitrary data until properly destroyed.
