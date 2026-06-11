# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_fq.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_qdisc_fq.c`
Large fair-queueing qdisc implementation using global flow maps, refcounted flow objects, rbtree-ordered packet queues and delayed-flow trees, new/old flow lists, watchdog scheduling, GC, and per-flow credits. It is a substantial systems test of BPF qdisc infrastructure, kptr/refcount/list/rbtree primitives, and scheduling logic; study focus should be on shared-global-state caveats, throttling transitions, and cleanup paths.
