# Research: sources/bcc/libbpf-tools/tcpstates.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcpstates.bpf.c`
eBPF tracer for TCP state transitions using `sock/inet_sock_set_state`. It optionally filters by local/remote port membership maps and family, maintains per-socket timestamps to compute delta between transitions, and emits an event for every accepted transition. Risk-wise, `timestamps` only tracks the immediately previous state time, so `delta_us` is per-transition duration, not whole-connection age.
