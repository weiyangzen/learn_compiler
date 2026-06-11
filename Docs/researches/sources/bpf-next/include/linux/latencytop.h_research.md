# Research: sources/bpf-next/include/linux/latencytop.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/latencytop.h`
Conditional interface for scheduler latency accounting used by LatencyTop. When `CONFIG_LATENCYTOP` is enabled it defines `struct latency_record`, globals like `latencytop_enabled`, and inline gating for `account_scheduler_latency()`; otherwise it compiles to no-ops.

Its integration role is low-overhead optional instrumentation from scheduler/task code. Risk is mostly config blindness: callers may assume accounting exists, but the disabled build erases behavior entirely.
