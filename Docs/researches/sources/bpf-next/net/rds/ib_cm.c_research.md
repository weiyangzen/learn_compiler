# Research: sources/bpf-next/net/rds/ib_cm.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/ib_cm.c`
- Purpose: RDMA CM and queue-pair management for RDS/IB, including protocol negotiation, CQ/tasklet handlers, active/passive connect flows, and connection shutdown.
- Important symbols: `rds_ib_cm_connect_complete()`, `rds_ib_cm_fill_conn_param()`, `rds_ib_protocol_compatible()`, `rds_ib_cm_handle_connect()`, `rds_ib_cm_initiate_connect()`, `rds_ib_setup_qp()`, and `rds_ib_conn_path_shutdown()`.
- Dependencies: `struct rds_ib_connection`/`rds_ib_device`, ring/send/recv helpers, MR flushing, RDMA CM/QP/CQ APIs, and generic RDS connection state transitions.
- Integration role: operational center of the IB transport. It translates RDS connection objects into RDMA resources and negotiates wire compatibility and flow-control credits with peers.
- Risks and study notes: passive-connect path both validates protocol and synthesizes/looks up an RDS connection, including special handling for IPv6 link-local interface indices; shutdown is intentionally defensive and can run after partial setup; CQ tasklets drive both data progress and ACK handling, so quiesce ordering matters.
