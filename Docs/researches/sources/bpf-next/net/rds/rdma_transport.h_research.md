# Research: sources/bpf-next/net/rds/rdma_transport.h

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/rdma_transport.h`
- Purpose: shared constants and prototypes for RDMA transport setup.
- Important symbols: `RDS_CM_PORT`, `RDS_RDMA_RESOLVE_TIMEOUT_MS`, `RDS_RDMA_REJ_INCOMPAT`, CM handler prototypes, and `rds_ib_init`/`rds_ib_exit` declarations.
- Dependencies/integration/risks: encapsulates compatibility constants; study note is the dual-port compatibility story (`RDS_PORT` vs `RDS_CM_PORT`) reflected here and in `rds.h`.
