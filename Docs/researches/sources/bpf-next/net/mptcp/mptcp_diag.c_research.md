# Research: sources/bpf-next/net/mptcp/mptcp_diag.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/mptcp_diag.c`
- Purpose: SOCK_DIAG handler for whole MPTCP sockets, including dump-all and dump-one operations.
- Important symbols/config: `mptcp_diag_dump()` iterates live MPTCP sockets via token table; `mptcp_diag_dump_listeners()` separately walks TCP listen hash buckets to surface MPTCP listeners; `mptcp_diag_get_info()` fills queue lengths and optional `mptcp_info`.
- Dependencies: inet_diag infrastructure, token lookup/iteration helpers, listener hash tables from TCP, and netlink capability checks.
- Integration role: protocol-specific diagnostics for `IPPROTO_MPTCP`, complementing the TCP ULP subflow diagnostics from `diag.c`.
- Risks/study notes: listener dumping is careful about ULP name `"mptcp"` and cross-netns ownership; callback state in `cb->ctx` tracks both token-table and listen-hash iteration positions; dump sizing includes some slack (`+ 64`) rather than a strictly derived bound.
