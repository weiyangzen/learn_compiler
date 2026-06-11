# Research: sources/bpf-next/net/llc/llc_sap.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_sap.c`
- Purpose: SAP runtime engine and datagram delivery path. It allocates LLC skbs, runs the SAP FSM, and routes UI/XID/TEST traffic to matching SOCK_DGRAM sockets or multicast listeners.
- Important symbols: `llc_alloc_frame()`, `llc_save_primitive()`, `llc_sap_rtn_pdu()`, FSM helpers `llc_find_sap_trans()` / `llc_exec_sap_trans_actions()` / `llc_sap_next_state()`, ingress `llc_sap_handler()`, and lookup helpers for dgram/multicast sockets.
- Dependencies: relies on global SAP hash tables, the SAP FSM tables, socket queueing APIs, and low-level PDU decode/build helpers.
- Integration role: endpoint for `LLC_DEST_SAP` traffic from `llc_input.c`; also provides allocation helpers reused by SAP and station actions.
- Risks/study notes: `llc_sap_state_process()` assumes `skb->sk` is valid when delivering indications; the receive path sets ownership explicitly before entering it. Multicast delivery batches held sockets in a fixed stack array and flushes in chunks, which keeps lock hold times bounded but makes the code easy to misread.
