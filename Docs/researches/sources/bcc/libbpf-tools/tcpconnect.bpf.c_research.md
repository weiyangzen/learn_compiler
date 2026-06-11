# Research: sources/bcc/libbpf-tools/tcpconnect.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpconnect.bpf.c`
eBPF tracer/counter for outbound TCP connects. Entry probes cache `struct sock *` by TID in `sockets`; return probes either emit a perf `event` or increment `ipv4_count`/`ipv6_count` keyed by flow tuple, with optional PID/UID/port filtering and optional source-port capture. Integration depends on port filters being pre-htons’d by user space; study note: the counting and tracing paths share the same connect lifecycle but diverge late in `exit_tcp_connect()`.
