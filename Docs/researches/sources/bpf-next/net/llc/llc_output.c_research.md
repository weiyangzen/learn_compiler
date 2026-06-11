# Research: sources/bpf-next/net/llc/llc_output.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_output.c`
- Purpose: minimal transmit path for connectionless UI frames and MAC header setup.
- Important symbols: `llc_mac_hdr_init()` and `llc_build_and_send_ui_pkt()`.
- Dependencies: uses `dev_hard_header()`, `dev_queue_xmit()`, and LLC PDU builders (`llc_pdu_header_init()`, `llc_pdu_init_as_ui_cmd()`).
- Integration role: shared low-level output helper used by SAP/station/action code to place a valid 802.2 header over supported link-layer types.
- Risks/study notes: only `ARPHRD_ETHER` and `ARPHRD_LOOPBACK` are handled; anything else returns `-EINVAL`. Ownership is one-way: on MAC header failure the skb is freed here.
