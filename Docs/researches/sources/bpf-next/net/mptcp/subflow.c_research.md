# Research: sources/bpf-next/net/mptcp/subflow.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/mptcp/subflow.c`
- Purpose: core MPTCP subflow implementation for passive/active handshakes, request-socket setup, token/HMAC validation, fallback/reset paths, receive-side DSS mapping validation, and TCP ULP/socket-op overrides.
- Important symbols: request path (`subflow_init_req`, `subflow_check_req`, `subflow_syn_recv_sock`), active connect path (`subflow_finish_connect`, `__mptcp_subflow_connect`), crypto helpers (`subflow_generate_hmac`, `subflow_thmac_valid`, `subflow_hmac_valid`), mapping pipeline (`get_mapping_status`, `validate_mapping`, `validate_data_csum`, `mptcp_subflow_data_available`), lifecycle hooks (`subflow_ulp_init/release/clone`, `mptcp_subflow_drop_ctx`, `mptcp_subflow_reset`), init (`mptcp_subflow_init`, `mptcp_subflow_v6_init`).
- Dependencies/config: heavily coupled to `protocol.h`/MPTCP core helpers, TCP request-sock ops, skb MPTCP extensions, crypto SHA/HMAC helpers, tracepoints, and conditional IPv6 paths under `CONFIG_MPTCP_IPV6`; also disables TCP MD5 coexistence and BPF sockmap protocol override when configured.
- Integration role: this is the glue between TCP sockets and the logical MPTCP connection object; it installs custom AF ops / proto ops, creates and validates JOIN/MP_CAPABLE state, hands ownership of `msk` references across request/child sockets, and converts subflow receive queues plus DSS metadata into MPTCP-level data availability.
- Risks: the file is concurrency-heavy and stateful; subtle bugs are likely around request ownership, `sock_put` balancing, syncookie JOIN reconstruction, fallback-vs-reset decisions, mapping/csum state carried across multiple skbs, and lock ordering between listener/subflow/msk cleanup paths.
- Study notes: track three main state machines separately: handshake establishment, fallback/reset/error handling, and DSS mapping consumption; the repeated pattern is “parse option -> validate policy/token/HMAC -> attach or fallback -> propagate parent state”.
