# Research: sources/bpf-next/net/mptcp/sockopt.c

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/sockopt.c`

- Purpose: MPTCP-aware `setsockopt`/`getsockopt` layer. It decides which options apply only to the logical MPTCP socket, which must be mirrored to all subflows, which only affect the first subflow, and which are unsupported.
- Important symbols/configuration: `__mptcp_tcp_fallback()`, `sockopt_seq_reset()`, `sockopt_seq_inc()`, `mptcp_sockopt_sync_locked()`, `mptcp_supported_sockopt()`, and MPTCP diagnostics getters such as `mptcp_getsockopt_info()`, `mptcp_getsockopt_full_info()`, `mptcp_getsockopt_tcpinfo()`, `mptcp_getsockopt_subflow_addrs()`.
- Dependencies: TCP/IP socket option helpers, usercopy helpers, MPTCP diag structures from `<net/mptcp.h>`, and subflow iteration/sync hooks from `protocol.h`.
- Integration role: user-visible socket configuration flows through here. New subflows inherit accumulated socket settings via `mptcp_sockopt_sync_locked()` and the `setsockopt_seq` generation check, which is consumed during join/setup paths elsewhere.
- Risks: semantics intentionally differ between pre-connect first-subflow options, connected multi-subflow options, and fallback-to-TCP pass-through; several options are rejected because naive replication across subflows would break TCP or MPTCP invariants; sync correctness depends on every mutating path bumping `setsockopt_seq`.
- Study notes: the clearest pattern is to group options by propagation strategy: MPTCP-only state, first-subflow-only state, all-subflow replicated state, and unsupported state. The diagnostic getters are also the main ABI surface for userspace observability.
