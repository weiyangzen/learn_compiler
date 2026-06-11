# Research: sources/bpf-next/net/rds/send.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/send.c`
- Purpose: core RDS transmit path. Handles user `sendmsg()`, message queuing, retransmit bookkeeping, ACK-driven cleanup, probe/ping/pong generation, and transport dispatch for data, RDMA, and atomic operations.
- Important symbols/configuration: `send_batch_count` module param throttles `rds_send_xmit()` loop; `rds_send_path_reset()` rewinds per-path transmit state and requeues retransmits; `rds_send_xmit()` is the single-message-at-a-time engine guarded by `RDS_IN_XMIT`; `rds_send_queue_rm()` places a message on both socket and connection queues and assigns `h_sequence`; `rds_sendmsg()` validates sockaddr/CMSGs and selects a connection path; probe helpers are `rds_send_probe()`, `rds_send_ping()`, `rds_send_pong()`.
- Dependencies: heavily coupled to `rds.h` state/flags, transport ops (`xmit`, `xmit_rdma`, `xmit_atomic`, `xmit_path_prepare/complete`), congestion helpers, message lifetime helpers, workqueues, and sysctls such as `rds_sysctl_max_unacked_*`.
- Integration role: this is the boundary between socket API and transport-specific senders. TCP and other transports inherit the same queueing/ACK/removal semantics by implementing the transport hooks.
- Risks: dense locking/refcount choreography across `cp_lock`, `rs_lock`, `m_rs_lock`, waitqueues, and bitflags; error paths around `RDMA_MAP` cleanup and notifier movement are subtle; multipath catch-up logic intentionally delays nonzero lanes; `same_rm` stuck detection suggests possible forward-progress bugs under partial transport sends.
- Study notes: track the three message sub-ops separately (`rdma`, `atomic`, `data`); observe that messages move `send_queue -> retrans` before actual transmit; ACK cleanup ultimately funnels through `rds_send_remove_from_sock()`.
