# Research: sources/bpf-next/net/mptcp/options.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/options.c`
- Purpose: full MPTCP TCP-option parser, option selection logic for outgoing packets, DSS/window/checksum handling, and receive-side MPTCP state updates driven by parsed options.
- Important symbols/config: `mptcp_parse_option()` handles MP_CAPABLE, MP_JOIN, DSS, ADD_ADDR, RM_ADDR, MP_PRIO, MP_FASTCLOSE, MP_FAIL, and MP_RST; `mptcp_syn_options()`, `mptcp_synack_options()`, and `mptcp_established_options()` choose emitted options; `mptcp_write_options()` serializes them.
- Receive path role: `mptcp_incoming_options()` parses skb options, validates/adds ADD_ADDR HMACs, advances connection ACK/window state, updates DATA_FIN, and attaches `SKB_EXT_MPTCP` mapping metadata for payload-carrying packets.
- Data structures/deps: leans on `struct mptcp_options_received`, `struct mptcp_out_options`, `struct mptcp_ext`, `protocol.h`, SHA/HMAC helpers, tracepoints, and many PM callbacks.
- Integration role: this is the protocol-encoding core joining handshake state, PM signaling, checksum policy, fallback handling, and per-packet sequence accounting.
- Risks/study notes: very dense state machine with many mutual-exclusion rules; parser intentionally accepts some checksum-size mismatches so later code can enforce RFC behavior with resets/fallback; 64-bit sequence expansion and shared receive-window logic are subtle and concurrency-sensitive; study `mptcp_established_options()` and `mptcp_write_options()` together because they must stay consistent.
