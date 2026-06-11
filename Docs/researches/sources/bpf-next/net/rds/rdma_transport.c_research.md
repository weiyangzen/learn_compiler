# Research: sources/bpf-next/net/rds/rdma_transport.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/rdma_transport.c`
- Purpose: module entry/exit and RDMA CM listener/event glue for the IB/RDMA transport.
- Important symbols: `rds_rdma_cm_event_handler_cmn` dispatches CM events into transport hooks (`cm_handle_connect`, `cm_initiate_connect`, `cm_connect_complete`) and handles reject/drop cases; `rds_rdma_listen_init_common` sets up listeners; module init/exit wrap `rds_ib_init`/`rds_ib_exit`.
- Dependencies/integration/risks: tied to `rdma_cm`, `rds_ib_transport`, and connection state locks in `rds_connection`; two listeners preserve IPv4/IPv6 compatibility; risk is event-driven state races, especially when `cm_id->context` no longer matches `i_cm_id`.
