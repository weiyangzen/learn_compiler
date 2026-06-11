# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_custom_syncookie.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_custom_syncookie.c`
- Purpose: verifies a TC ingress BPF program handles SYN and ACK packets during local TCP/IPv6 and TCP/IPv4 loopback connection establishment, likely around custom syncookie processing.
- Important symbols/config: `setup_netns()` isolates a netns and enables ECN; `setup_tc()` creates loopback ingress qdisc and attaches `tcp_custom_syncookie`; `create_connection()` does a full connect/accept plus bidirectional message exchange.
- Dependencies: `test_tcp_custom_syncookie.skel.h`, `network_helpers.h`, `cgroup_helpers.h` include is unused in visible code, `ip link set lo up`.
- Integration role: combines tc ingress attachment with real socket traffic and BSS booleans `handled_syn`/`handled_ack` to verify the program observed both handshake phases.
- Risks: cleanup is best-effort via `system("tc qdisc del dev lo clsact")`; setup uses `unshare(CLONE_NEWNET)` and mutable sysctl state inside the new namespace.
- Study notes: the user-space side is intentionally minimal; the handshake semantics live entirely in the attached TC program.
