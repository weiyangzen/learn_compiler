# Research: sources/bpf-next/tools/testing/selftests/net/nat6to4.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nat6to4.sh`
Purpose: minimal runtime wrapper that creates one namespace, attaches `nat6to4.bpf.o` to loopback ingress via TC, and sends a multicast UDP datagram through `socat`. Important configuration is the `schedcls/egress4/snat4` section name and loopback default route via `127.0.0.2`. Dependencies: `ip`, `tc`, compiled BPF object, `socat`. Risks/study notes: this is more of a smoke invocation than an assertive test; there is no explicit output validation or cleanup trap.
