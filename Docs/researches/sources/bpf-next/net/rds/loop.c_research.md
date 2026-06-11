# Research: sources/bpf-next/net/rds/loop.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/loop.c`
- Purpose: loopback transport implementation that short-circuits send to receive for local delivery while still fitting the generic transport model.
- Important symbols: `rds_loop_xmit` reuses the embedded `rm->m_inc`, calls `rds_recv_incoming`, and immediately drops acked sends; connection tracking is via `struct rds_loop_connection` on `loop_conns`; netns cleanup uses `pernet_operations`.
- Dependencies/integration/risks: integrates as `rds_loop_transport` with custom `inc_free` and no generic RDMA/TCP path; unload path sets `rds_loop_unloading` and destroys outstanding conns; risk is transport asymmetry, since loopback bypasses normal xmit/refill/ack machinery.
