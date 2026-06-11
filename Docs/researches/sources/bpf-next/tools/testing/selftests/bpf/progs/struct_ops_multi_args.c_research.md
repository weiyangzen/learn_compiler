# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_multi_args.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_multi_args.c`
Verifier-negative test for tail calls in struct_ops programs with a `__ref` argument that is not the first parameter. `test_refcounted_multi()` extracts the third argument from raw `ctx`, releases it, then attempts `bpf_tail_call()`, and the annotated failure message documents the blanket prohibition.
