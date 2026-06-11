# Research: sources/bpf-next/net/rds/tcp.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp.c`
- Purpose: top-level RDS-over-TCP transport module. Owns transport registration, per-netns setup, socket callback interposition, sysctl wiring, connection object allocation, and teardown.
- Important symbols/configuration: `rds_tcp_transport` advertises TCP transport ops and marks `.t_mp_capable = 1`; `rds_tcp_set_callbacks()/restore/reset_callbacks()` replace TCP socket callbacks with RDS handlers; `rds_tcp_conn_alloc()` allocates one `rds_tcp_connection` per `RDS_MPATH_WORKERS`; per-net sysctls are `rds_tcp_sndbuf` and `rds_tcp_rcvbuf`.
- Dependencies: depends on `tcp.h` submodules (`tcp_connect.c`, `tcp_listen.c`, `tcp_recv.c`, `tcp_send.c`, `tcp_stats.c`), RDS connection core, pernet API, and generic socket/TCP internals.
- Integration role: transport glue between generic RDS connection/send/recv state machines and actual TCP sockets. Also provides info-export handlers for TCP-specific inspection.
- Risks: callback swapping and socket ownership transitions are concurrency-heavy; unload/netns teardown walks shared global connection lists; sysctl writes forcibly drop live paths to retune sockets.
- Study notes: watch the dual tracking lists: `rds_tcp_tc_list` for info export and `rds_tcp_conn_list` for lifetime cleanup. IPv4-only vs IPv6-inclusive counters are intentionally अलग.
