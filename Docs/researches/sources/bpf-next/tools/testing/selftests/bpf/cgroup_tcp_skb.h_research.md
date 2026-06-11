# Research: sources/bpf-next/tools/testing/selftests/bpf/cgroup_tcp_skb.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_tcp_skb.h`
- Purpose: defines a socket state-machine enum used to track TCP message flow in cgroup skb tests.
- Important symbols: states from `INIT` through `TIME_WAIT`, including split states like `SYN_RECV_SENDING_SYN_ACK` and `CLOSE_WAIT_SENDING_ACK`.
- Dependencies/integration: shared header for tests needing these state IDs.
- Risks/study notes: comments explicitly document that this is not a pure RFC 9293 state machine; it is modified to model outbound message tracking.
