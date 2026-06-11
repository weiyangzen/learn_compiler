# Research: sources/bpf-next/include/trace/events/mptcp.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mptcp.h`
- Purpose: traces MPTCP subflow send selection, mapping metadata, ACK/window evolution, receive-buffer growth, and mapping-status checks.
- Important symbols: `mptcp_subflow_get_send`, `mptcp_dump_mpext` class, `ack_update_msk`, `subflow_check_data_avail`, and `mptcp_rcvbuf_grow`; includes symbolic mapping-status output and address-storage helpers from `net_probe_common.h`.
- Dependencies/integration: depends on MPTCP/TCP/IPv6 internals, skb/socket state, and helper functions like `mptcp_rtt_us_est()`.
- Risk/study note: several events expose transient transport heuristics (`pace`, `ratio`, window ends), so they are best read as scheduler/flow-control diagnostics rather than protocol invariants.
