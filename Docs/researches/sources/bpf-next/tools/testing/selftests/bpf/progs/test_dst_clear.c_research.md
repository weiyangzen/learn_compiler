# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_dst_clear.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_dst_clear.c`
TC egress test for routing destination invalidation after `bpf_skb_adjust_room()` encapsulation. Important symbols are `bpf_cast_to_kern_ctx()` to access `struct sk_buff`, `_skb_refdst`, UDP port filtering, and the `had_dst`/`dst_cleared` globals. It integrates as a low-level skb metadata correctness test; the risk is high kernel-ABI sensitivity because it inspects internal `sk_buff` state.
