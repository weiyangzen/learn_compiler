# Research: sources/bpf-next/net/rds/connection.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/connection.c`
- Purpose: global RDS connection table, connection/path creation, teardown, reconnect scheduling, and connection-oriented info export.
- Important symbols: hash table `rds_conn_hash`, `__rds_conn_create()` with loopback/passive-connection special cases, `rds_conn_shutdown()`, `rds_conn_destroy()`, `rds_conn_path_drop()`, and info walkers such as `rds_for_each_conn_info()`.
- Dependencies: transports provide `conn_alloc`, `conn_free`, `conn_path_connect`, and `conn_path_shutdown`; congestion maps are acquired per connection; workqueues per path drive send/recv/connect/down workers.
- Integration role: transport-neutral backbone for RDS session state. Socket send paths resolve/create connections here, and transport modules populate `c_transport_data`.
- Risks and study notes: duplicate-creation races are explicitly handled after transport allocation; multipath support is partial and several info paths only report path 0; some recent hardening is visible in zeroing per-item info buffers before copying to userspace, which suggests prior info-leak risk in these export APIs.
