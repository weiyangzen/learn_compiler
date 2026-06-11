# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_ctx.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_ctx.c`
Netfilter context-access suite validating field sizes, read-only rules, and a realistic packet parse using `bpf_dynptr_from_skb()`/`bpf_dynptr_slice()`. Important symbols are `struct bpf_nf_ctx`, invalid raw field access tests, and `with_valid_ctx_access_test6()` which reads both `skb` and `state` and branches on IP/TCP fields. Integration role is verifier ABI coverage for the netfilter program context; risk is context-layout or read/write policy drift.
