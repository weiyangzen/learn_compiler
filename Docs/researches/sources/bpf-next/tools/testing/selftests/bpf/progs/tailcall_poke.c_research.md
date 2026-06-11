# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_poke.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_poke.c`
Tests tail-call “poke” behavior for fentry attachments. Optional `?fentry` program `test` tail-calls through a prog array on `bpf_fentry_test1`, while `call1` and `call2` are ordinary fentry programs on the same hook; the interesting integration point is interaction between multiple attached tracing programs and static tail-call updates.
