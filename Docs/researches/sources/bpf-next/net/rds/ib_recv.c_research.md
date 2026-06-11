# Research: sources/bpf-next/net/rds/ib_recv.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/ib_recv.c`
- Purpose: receive-ring setup, posted-buffer refill, ACK-only frame handling, fragment reassembly, and congestion bitmap receive for the IB transport.
- Important symbols: `rds_ib_recv_refill` posts `ib_post_recv` entries from `i_recv_ring`; `rds_ib_process_recv` validates header checksum, updates ACK/credit state, builds `rds_ib_incoming` from `r_frag` chains, and dispatches via `rds_recv_incoming`; `rds_ib_set_ack`/`rds_ib_attempt_ack`/`rds_ib_send_ack` implement deferred and piggyback ACK semantics.
- Dependencies/integration/risks: depends on ring helpers in `ib_ring.c`, generic receive path in `recv.c`, page fragments from `page.c`, and send credits from `ib_send.c`; per-CPU refill caches reduce allocation pressure; risks are refill races, frag/header mismatch forcing reconnects, and subtle ordering between ACK flags, credits, and CQ-driven refill.
