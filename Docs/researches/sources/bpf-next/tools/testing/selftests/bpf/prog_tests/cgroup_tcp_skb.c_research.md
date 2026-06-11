# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_tcp_skb.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_tcp_skb.c`
- Purpose: drives four TCP client/server placement and close-order scenarios around a test cgroup to validate `cgroup_skb/{egress,ingress}` programs observe expected handshake/teardown packets. Key helpers are `install_filters()`, `talk_to_cgroup()`, `talk_to_outside()`, `close_connection()`, and `test_cgroup_tcp_skb()`.
- Dependencies/integration: uses `cgroup_tcp_skb.skel.h`, `cgroup_helpers.h`, `network_helpers.h`, and shared BSS state such as `g_sock_port`, `g_packet_count`, `g_unexpected`, `g_sock_state`. Risks/study notes: timing-sensitive polling with `usleep()` and packet counters can be flaky; assertions encode TCP state expectations (`CLOSED`, `TIME_WAIT`) for each attach-program combination.
