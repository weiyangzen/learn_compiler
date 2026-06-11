# Research: sources/bpf-next/drivers/infiniband/hw/irdma/cm.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/cm.c`
- Purpose: full iWARP connection-manager implementation for `irdma`: listener management, SYN/MPA handshake, address resolution, retransmit timer, CM event delivery, QP association/disconnect, and interface/qhash reaction.
- Important symbols: handshake/frame path is `irdma_form_*_cm_frame()`, `irdma_send_syn()`, `irdma_send_mpa_request()`, `irdma_parse_mpa()`, `irdma_negotiate_mpa_v2_ird_ord()`, and packet handlers `irdma_handle_syn_pkt()`, `irdma_handle_synack_pkt()`, `irdma_handle_ack_pkt()`, `irdma_handle_rst_pkt()`. Object creation/lifetime centers on `irdma_make_cm_node()`, `irdma_make_listen_node()`, `irdma_rem_ref_cm_node()`, and timer/event helpers.
- Integration role: bridges wire-level TCP/MPA/iWARP session establishment to RDMA CM upper-layer callbacks (`iw_cm_event`) and to QP offload setup (`irdma_cm_init_tsa_conn()`). It also manipulates hardware-side qhash/APBVT/ARP/AH state through many external helpers.
- Dependencies: deeply tied to network stack APIs (`ip_route_output`, neighbor lookup, IPv6 address walks, VLAN helpers), RDMA CM interfaces, PUDA packet buffers, and a large unseen `irdma` control/hardware layer. Workqueues, RCU hash tables, timers, and refcounts are all central.
- Risks: state machine complexity is high, especially around retransmission, passive accept races, simultaneous close, and fallback from MPA v2 to v1; list and hash traversal mix locks and RCU; multiple code paths manually juggle refcounts on CM nodes, listeners, QPs, packet buffers, and CM IDs.
- Protocol notes: supports IPv4 and IPv6, wildcard listeners, MPA v1/v2, VLAN priority handling, RDMA0 read/write negotiation, and both gen1/gen2 frame construction paths (`form_uda_cm_frame` vs `form_ah_cm_frame`).
- Study notes: read in slices rather than linearly: 1) data structures and helpers, 2) packet parsing/building, 3) timers/retransmits, 4) listener/node lifecycle, 5) upper-layer verbs (`connect`, `accept`, `reject`, `create_listen`, `destroy_listen`).
