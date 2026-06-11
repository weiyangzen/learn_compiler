# Research: sources/bpf-next/net/rds/ib.h

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/ib.h`
- Purpose: shared internal ABI for RDS/IB transport implementation.
- Important symbols: protocol constants like `RDS_IB_SUPPORTED_PROTOCOLS`, large state carriers `struct rds_ib_connection` and `struct rds_ib_device`, private-data formats `struct rds_ib_connect_private` / `struct rds6_ib_connect_private`, and the full prototype surface across `ib*.c`.
- Dependencies: RDMA/IB headers, core `rds.h`, and `rdma_transport.h`.
- Integration role: defines cross-file contract boundaries for connection management, rings, recv/send, MR handling, stats, and sysctls.
- Risks and study notes: layout of connection private-data structs is ABI-sensitive and explicitly append-only; credit packing macros (`IB_GET_*`, `IB_SET_*`) make `atomic_t` size assumptions; many fields are accessed from CQ/tasklet context, so study locking/atomic annotations before changing them.
