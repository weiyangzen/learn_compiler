# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_tcp_skb.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_tcp_skb.c`
State-machine checker for TCP packet direction and flags across cgroup_skb ingress/egress hooks, covering server/client connect and close paths via global `g_sock_state`, `g_unexpected`, and `g_packet_count`. Role is validating observed packet sequences against socket state transitions; study note is that all logic depends on the externally defined enum values in `cgroup_tcp_skb.h`.
