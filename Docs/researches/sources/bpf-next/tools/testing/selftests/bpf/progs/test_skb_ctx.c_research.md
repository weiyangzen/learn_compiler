# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_skb_ctx.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_skb_ctx.c`
Context-field mutability test for `struct __sk_buff`. The TC program checks and increments `skb->cb[]`, `priority`, `tstamp`, and `mark`, then validates read-only fields like `wire_len`, `gso_segs`, `gso_size`, and interface indexes. It integrates as ABI/access-policy coverage for skb context fields.
