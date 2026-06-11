# Research: sources/bpf-next/include/trace/events/sock.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sock.h`
- Purpose: traces generic socket pressure/state events for receive queue exhaustion, buffer-accounting limits, inet state transitions, async errors, readiness callbacks, and send/recv lengths.
- Important symbols/configuration: symbolic enum export/mapping for families, inet protocols, TCP states, and socket memory kind; `inet_sock_set_state` and `inet_sk_error_report` capture both IPv4 and IPv6 address forms using `TP_STORE_ADDRS`; `sock_msg_length` class interprets `ret` differently for normal I/O vs `MSG_PEEK`.
- Dependencies/integration/risk/study notes: depends on `sock`, `inet_sock`, IPv6 helpers, and `trace/events/net_probe_common.h`; integrates across TCP/SCTP/MPTCP inet sockets. Visible limitation: family/protocol symbolic maps are intentionally narrow and only cover the explicitly listed constants.
