# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall3.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall3.c`
Tests `prog == NULL` handling and self-tail-call counting. `entry()` first jumps to empty slot 1, then to slot 0; `classifier_0()` increments global `count` and tail-calls itself again, so the harness can observe limit behavior.
