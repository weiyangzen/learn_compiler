# Research: sources/bpf-next/net/rds/tcp_send.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp_send.c`
- Purpose: TCP transport implementation of the generic RDS transmit hook.
- Important symbols/configuration: `rds_tcp_xmit_path_prepare/complete()` toggle TCP corking around a send batch; `rds_tcp_xmit()` maps an RDS message to a TCP header write plus page-spliced payload writes; `rds_tcp_is_acked()` interprets `m_ack_seq` against TCP `snd_una`; `rds_tcp_write_space()` converts TCP buffer progress into RDS ACK cleanup and send-worker wakeups.
- Dependencies: called from generic `rds_send_xmit()`; depends on TCP send APIs, `rds_send_path_drop_acked()`, and per-connection ACK sequence tracking in `struct rds_tcp_connection`.
- Integration role: the concrete sender for RDS/TCP and the place where TCP byte-level ACKs become RDS message-level completion.
- Risks: correctness depends on setting `RDS_MSG_HAS_ACK_SEQ` only after `m_ack_seq` is fully initialized; short writes/EAGAIN are normal and must not look fatal; non-EAGAIN send failures trigger path drop/reconnect.
- Study notes: payload uses `MSG_SPLICE_PAGES`, so page-backed SG entries matter; write-space callback reasserts `SOCK_NOSPACE` deliberately to keep future ACK notifications flowing.
