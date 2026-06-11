# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__tail_call.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__tail_call.c`
Negative ref-lifetime test combining a referenced argument with `bpf_tail_call()`. The program releases the task first, but the verifier still rejects tail calls in this context; the annotated message captures that rule directly.
