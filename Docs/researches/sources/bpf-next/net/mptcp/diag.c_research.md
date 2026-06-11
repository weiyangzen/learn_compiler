# Research: sources/bpf-next/net/mptcp/diag.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/diag.c`
- Purpose: attaches MPTCP subflow-specific information to inet_diag ULP reporting for TCP sockets carrying the MPTCP ULP.
- Important symbols/config: `subflow_get_info()` emits nested `INET_ULP_INFO_MPTCP` attributes such as local/remote tokens, IDs, flags, and optionally mapping/sequence counters for `CAP_NET_ADMIN`; `subflow_get_info_size()` sizes the payload.
- Dependencies: `inet_csk(sk)->icsk_ulp_data`, `lock_sock_fast()`, RCU, netlink attribute helpers, and `protocol.h`.
- Integration role: `mptcp_diag_subflow_init()` plugs these callbacks into `struct tcp_ulp_ops`, augmenting existing TCP diag behavior rather than defining a separate protocol family.
- Risks/study notes: the code intentionally skips listeners; locking is mixed fast-socket-lock plus RCU because subflow ULP state can disappear; the admin-only branch exposes sequence mapping internals that are sensitive but useful for debugging.
