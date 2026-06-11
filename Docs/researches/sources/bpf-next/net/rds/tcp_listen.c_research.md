# Research: sources/bpf-next/net/rds/tcp_listen.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp_listen.c`
- Purpose: incoming TCP accept path for RDS/TCP, including listener initialization, accepted-socket routing to connection paths, and listener callback handling.
- Important symbols/configuration: `rds_tcp_keepalive()` programs short keepalive timers; `rds_tcp_accept_one_path()` selects a free `cp` using source-port modulo when sport indexing is enabled; `rds_tcp_accept_one()` accepts/stashes/reset/drops sockets based on address ordering and slot availability; `rds_tcp_listen_init()/stop()` create and dismantle the kernel listen socket on port `RDS_TCP_PORT`.
- Dependencies: depends on `rds_conn_create()`, `rds_conn_path_transition/drop/connect_if_down`, `rds_send_ping()`, and the callback-install functions from `tcp.c`.
- Integration role: server-side complement to `tcp_connect.c`; feeds accepted TCP sockets into existing or newly created RDS connections.
- Risks: preserving `rds_tcp_accepted_sock` on `-ENOBUFS` is critical because data may already be ACKed at TCP level; path-0 special-casing and address ordering logic are essential to avoid connection duels and lane mismatch.
- Study notes: `rds_tcp_listen_data_ready()` is attached to the listening socket and queues accept work only for `TCP_LISTEN`; child sockets use the original readability callback.
