# Research: sources/bcc/libbpf-tools/tcpconnlat.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnlat.bpf.c`
eBPF latency tracer for TCP connection establishment. It stores `piddata` keyed by `struct sock *` when `tcp_v4_connect`/`tcp_v6_connect` fire, then on `tcp_rcv_state_process` for `TCP_SYN_SENT` computes connection latency and emits an event, with cleanup also on `tcp_destroy_sock`. Key filters are `targ_min_us` and `targ_tgid`; study note: failed or abandoned connects are cleaned indirectly, so the map lifecycle is broader than just successful handshakes.
