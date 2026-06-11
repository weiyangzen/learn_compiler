# Research: sources/bpf-next/net/can/j1939/transport.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/can/j1939/transport.c`
- Purpose: implements J1939 transport protocol sessioning for simple frames, TP, and ETP, including transmit/receive state machines, packet segmentation/reassembly, abort handling, and session lifecycle on top of CAN sk_buffs.
- Important symbols and deps: TP/ETP PGN and command constants, `enum j1939_xtp_abort`, module-tunable globals `j1939_tp_block`, `j1939_tp_packet_delay`, `j1939_tp_padding`; core entry points are `j1939_tp_send()`, `j1939_tp_recv()`, `j1939_simple_recv()`, `j1939_cancel_active_session()`, `j1939_tp_init()`. It depends heavily on `j1939_priv`, `j1939_session`, socket errqueue helpers, address-claim fixups, CAN skb extensions, and hrtimers.
- Integration, risks, study notes: active sessions are tracked under `active_session_list_lock` with kref ownership and timer-held refs, so timer cancel/deactivate ordering is critical; `j1939_tp_txtimer()` and `j1939_tp_rxtimer()` are the main async drivers. Study the flow as `send/new session -> RTS/BAM -> CTS/DPO/DAT/EOMA -> completion/abort`, and watch for edge cases around broadcast TP, retransmit exhaustion, duplicate CTS/data, PGN mismatches, and refcount drops in error paths.
