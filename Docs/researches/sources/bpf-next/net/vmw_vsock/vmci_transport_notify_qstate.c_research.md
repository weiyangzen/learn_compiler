# Research: sources/bpf-next/net/vmw_vsock/vmci_transport_notify_qstate.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify_qstate.c`
- Purpose: alternate VMCI notify backend using queue-state inference rather than explicit waiting packets for most conditions.
- Important symbols/config: `PKT_FIELD()` maps into `notify.pkt_q_state`; exported ops table is `vmci_transport_notify_pkt_q_state_ops`. Helpers include `vsock_block_update_write_window()`, `vmci_transport_notify_waiting_write()`, and read/write handlers for only `READ` and `WROTE` packet types.
- Dependencies: same VMCI queue/send APIs as packet mode, but fewer packet types; uses `smp_mb()` around queue fullness/emptiness checks.
- Integration role: supports “always on control packet” operation with simpler receive/send hooks; `recv_pre_dequeue`/`send_pre_block`/`send_pre_enqueue` are explicit NOPs here.
- Risks: heuristics infer peer waiting state from transitions like queue becoming full/empty; that is simpler but more timing-sensitive. Memory barriers are essential for correct visibility of queue state.
- Study notes: useful contrast with `vmci_transport_notify.c`: qstate mode removes explicit `WAITING_READ/WAITING_WRITE` packet handling and instead derives notifications from queue occupancy edges.
