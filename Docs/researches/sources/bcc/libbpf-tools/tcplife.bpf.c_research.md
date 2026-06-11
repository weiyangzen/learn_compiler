# Research: sources/bcc/libbpf-tools/tcplife.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcplife.bpf.c`
eBPF program that tracks full TCP connection lifetimes via `sock/inet_sock_set_state`. It records birth timestamps in `birth`, optionally remembers initiating PID/COMM in `idents`, and on transition to `TCP_CLOSE` emits bytes sent/received plus lifespan and endpoint metadata. Risks include concurrent map churn keyed by `struct sock *` and the reliance on state-transition semantics rather than syscall context, which is why `idents` exists.
