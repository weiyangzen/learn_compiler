# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_skc_cls_ingress.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_btf_skc_cls_ingress.c`
TC ingress test for BTF socket-class conversion helpers and syncookie helpers. It parses IPv4/IPv6 TCP traffic to a known test destination, uses `bpf_skc_lookup_tcp()`, converts to request_sock or tcp_sock when appropriate, may `bpf_sk_assign()` the skb, and exercises `bpf_tcp_gen_syncookie()`/`bpf_tcp_check_syncookie()`; risks are packet parsing bounds and socket-state branching.
