# Research: sources/bpf-next/net/vmw_vsock/vmci_transport_notify.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify.c`
- Purpose: packet-based VMCI vsock notification backend implementing poll/recv/send callbacks in `vmci_transport_notify_pkt_ops`; manages peer wakeups for readable/writable queue conditions.
- Important symbols/config: `PKT_FIELD()` aliases `vmci_trans(vsk)->notify.pkt.*`; behavior is heavily gated by `VSOCK_OPTIMIZATION_WAITING_NOTIFY` and `VSOCK_OPTIMIZATION_FLOW_CONTROL`. Core paths are `send_waiting_read()`, `send_waiting_write()`, `vmci_transport_send_read_notification()`, and packet handlers for `WROTE/READ/WAITING_*`.
- Dependencies: relies on VMCI queue helpers (`vmci_qpair_*`), transport send helpers (`vmci_transport_send_{read,wrote,...}`), socket callbacks (`sk->sk_write_space`, `vsock_data_ready`), and per-socket transport state in `vmci_trans(vsk)`.
- Integration role: plugs into stream poll/block/dequeue/enqueue flow; it records queue generation/wrap state, sends explicit waiting packets before blocking, and clears waiting flags when peer notifications are successfully transmitted.
- Risks: resend logic only logs after `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`; comments note missing deferred retry work. Queue-generation math and wrap detection are correctness-critical. Build-time feature flags create materially different runtime behavior paths.
- Study notes: compare with `vmci_transport_notify_qstate.c` to see old/new protocol split; watch `write_notify_window` shrink/grow rules, since that is the flow-control mechanism.
