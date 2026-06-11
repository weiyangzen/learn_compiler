# Research: sources/bpf-next/net/rds/af_rds.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/af_rds.c`
- Purpose: implements AF_RDS sockets, module init/exit, socket options/ioctls, poll behavior, and socket info export hooks.
- Important symbols: `rds_release()` tears down binding, congestion tracking, send/RDMA state, and notifications; `rds_poll()` exposes RDS-specific semantics around congestion and completions; `rds_setsockopt()`/`rds_getsockopt()` wire RDS control ABI; `rds_create()` and `rds_family_ops` register the socket family.
- Dependencies: wide use of helpers from the rest of RDS (`bind`, congestion, message, RDMA, transport selection, info export); IPv4/IPv6 address handling is embedded directly.
- Integration role: userspace ABI entry point for the whole subsystem. Every bind/connect/send/recv path begins here and delegates into transport-neutral or transport-specific helpers.
- Risks and study notes: poll semantics are intentionally nonstandard and important for userspace compatibility; transport selection can be deferred until bind or pinned early with `SO_RDS_TRANSPORT`; release path assumes helpers like `rds_clear_recv_queue()` serialize against RX-side access.
