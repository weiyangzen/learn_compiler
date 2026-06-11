# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_fail.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_fail.c`
Collection of verifier-negative tail-call cases. Each `?tc` program places `bpf_tail_call_static()` inside a forbidden region: spin lock held, RCU read lock held, preemption guard held, or with a live ref from `bpf_obj_new()`; the annotated messages document the policy constraints around tail calls.
