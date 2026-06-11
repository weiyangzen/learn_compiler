# Research: sources/bcc/libbpf-tools/tcppktlat.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcppktlat.bpf.c`
eBPF tracer for latency from TCP packet arrival (`tcp_probe`) to user-space pickup (`tcp_rcv_space_adjust`). It keys start times by a socket identity from `get_sock_ident()`, filters by PID/TID/ports/min-latency, and emits through the compat buffer helpers (`reserve_buf`, `submit_buf`). Study note: each socket tracks only one start timestamp, so this measures the latest observed packet-to-consume delay rather than a queue of outstanding packets.
