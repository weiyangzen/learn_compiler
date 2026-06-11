# Research: sources/bpf-next/net/rds/tcp_recv.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp_recv.c`
- Purpose: receive-side framing for RDS over TCP. Reassembles an RDS header and payload from TCP stream skbs, delivers completed messages, and handles congestion-map packets specially.
- Important symbols/configuration: `struct rds_tcp_incoming` wraps `rds_incoming` plus an skb list; `rds_tcp_data_recv()` is the `tcp_read_sock()` callback that incrementally fills header/data; `rds_tcp_cong_recv()` copies a full congestion bitmap into the connection’s congestion map; `rds_tcp_data_ready()` tries atomic-context draining and schedules worker fallback on `-ENOMEM`.
- Dependencies: uses `tcp_read_sock`, skb clone/extract helpers, RDS incoming delivery (`rds_recv_incoming`), congestion APIs, and TCP callback interposition from `tcp.c`.
- Integration role: stream-to-message decoder for the TCP transport, invoked both from callback context and the receive worker.
- Risks: partial-header/partial-payload bookkeeping (`t_tinc_hdr_rem`, `t_tinc_data_rem`) must survive callback/workqueue interleaving; memory pressure can defer processing; bad length fields can corrupt expectations.
- Study notes: completed `tinc` ownership transfers through `rds_inc_put()` after handoff; receive queue emptying also wakes shutdown waiters.
