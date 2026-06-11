# Research: sources/bpf-next/net/mptcp/fastopen.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/fastopen.c`
- Purpose: bridges TCP Fast Open receive-side data into the MPTCP-level receive queue during MPTFO handshake setup.
- Important symbols/config: `mptcp_fastopen_subflow_synack_set_params()` detaches the TFO skb from the subflow receive queue, adjusts `copied_seq` and `ssn_offset`, rewrites `MPTCP_SKB_CB` mapping metadata, and requeues the skb on the MPTCP socket.
- Dependencies: subflow and connection sockets, skb ownership/forward-memory helpers, and `protocol.h`.
- Integration role: special-case handoff so early TFO payload becomes visible at the MPTCP connection layer without belonging to the MPTCP sequence space.
- Risks/study notes: comments explain the key semantic mismatch: copied fast-open bytes are not in MPTCP DSN space; this path assumes one skb is present on the receive queue and warns otherwise.
