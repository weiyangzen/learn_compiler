# Research: sources/bpf-next/net/rds/cong.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/cong.c`
- Purpose: receive-side congestion bitmap management for RDS, including per-address congestion maps, sender blocking/wakeup, and monitoring notifications.
- Important symbols: global generation `rds_cong_generation`, RB-tree `rds_cong_tree`, `struct rds_cong_map` allocation via `rds_cong_from_addr()`, and operational helpers `rds_cong_set_bit()`, `rds_cong_clear_bit()`, `rds_cong_wait()`, and `rds_cong_queue_updates()`.
- Dependencies: RDS connections attach to maps through `rds_cong_add_conn()`, sockets optionally join `rds_cong_monitor`, and transports send serialized congestion updates created by `rds_cong_update_alloc()`.
- Integration role: backpressure mechanism for the protocol. Receivers mark bound ports congested when receive-buffer accounting overflows, and senders consult/wait on the remote bitmap before sending.
- Risks and study notes: locking is deliberately global and IRQ-safe because updates can happen in interrupt context; userspace-visible poll wakeups are driven by generation changes rather than precise destination knowledge; memory for congestion bitmaps persists until module exit.
