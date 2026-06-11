# Research: sources/bpf-next/net/rds/ib.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/ib.c`
- Purpose: top-level RDS/Infiniband transport registration, device discovery, per-device capability/pool setup, and transport info export.
- Important symbols: module params for MR pool sizing and retry count, `struct ib_client rds_ib_client`, `rds_ib_add_one()`/`rds_ib_remove_one()` device lifecycle, `rds_ib_laddr_check()`, and transport vtable `rds_ib_transport`.
- Dependencies: IB core/CM APIs, MR pool helpers from `ib_mr.*`, receive/sysctl support from other RDS IB files, and core connection/transport registration APIs.
- Integration role: binds RDMA hardware presence into the generic RDS transport interface. New devices become candidates for address binding and active connections once registered here.
- Risks and study notes: device lifetime uses RCU plus explicit refcounts because incoming connects and device removal race; only `RDMA_NODE_IB_CA` with FRWR support are accepted; unloading state is exposed through `t_unloading` to prevent reconnect churn during teardown.
