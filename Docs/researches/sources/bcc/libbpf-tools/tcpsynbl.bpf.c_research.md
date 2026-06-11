# Research: sources/bcc/libbpf-tools/tcpsynbl.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpsynbl.bpf.c`
eBPF histogrammer for SYN backlog usage. On `tcp_v4_syn_recv_sock`/`tcp_v6_syn_recv_sock` it reads `sk_max_ack_backlog` and current `sk_ack_backlog`, then increments a log2 histogram keyed by the maximum backlog. Integration is simple and self-contained; the output is a per-listener-capacity distribution rather than per-socket identity.
