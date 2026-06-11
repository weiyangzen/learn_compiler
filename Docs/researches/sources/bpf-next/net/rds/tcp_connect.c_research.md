# Research: sources/bpf-next/net/rds/tcp_connect.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp_connect.c`
- Purpose: manages outbound TCP connection establishment, state-change callback handling, and path shutdown for RDS/TCP.
- Important symbols/configuration: `rds_tcp_state_change()` maps TCP state transitions into RDS path transitions/drops; `rds_tcp_conn_path_connect()` creates/binds a kernel TCP socket, encodes `cp_index` into the low bits of the ephemeral source port, installs callbacks, and starts nonblocking connect; `rds_tcp_conn_path_shutdown()` gracefully shuts down, drains receive data, drops acked sends, and restores callbacks.
- Dependencies: uses `rds_addr_cmp()`, `rds_connect_path_complete()`, `rds_send_path_drop_acked()`, `rds_tcp_is_acked()`, and TCP socket helpers.
- Integration role: connection-state bridge between RDS path lifecycle (`DOWN/CONNECTING/UP/...`) and TCP’s state machine.
- Risks: duelling SYN handling is subtle and intentionally transitions through `RDS_CONN_RESETTING`; shutdown waits up to 5 seconds for receive drain and may still drop messages if TCP does not advance.
- Study notes: the source-port modulo scheme is the visible multipath lane selector; callbacks are set before `kernel_connect()` because TCP may start calling them immediately.
