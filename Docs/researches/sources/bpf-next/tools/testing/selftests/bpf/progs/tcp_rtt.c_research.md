# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_rtt.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_rtt.c`
Sockops program that records TCP RTT callback data into per-socket storage. It enables RTT callbacks on `BPF_SOCK_OPS_TCP_CONNECT_CB`, then on `BPF_SOCK_OPS_RTT_CB` copies selected `bpf_tcp_sock` fields and `ctx->args[]` into `socket_storage_map`; this is a clean example of sockops + sk_storage integration.
