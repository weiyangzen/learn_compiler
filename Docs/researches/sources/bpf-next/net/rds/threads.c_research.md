# Research: sources/bpf-next/net/rds/threads.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/threads.c`
- Purpose: shared RDS worker-thread infrastructure plus reconnect backoff and IPv6 address comparison helper.
- Important symbols/configuration: `rds_wq` is a singlethread workqueue (`krdsd`); `rds_connect_path_complete()` transitions to `UP` and queues immediate send/recv work; `rds_queue_reconnect()` performs random exponential backoff bounded by RDS sysctls; `rds_connect_worker()`, `rds_send_worker()`, `rds_recv_worker()`, `rds_shutdown_worker()` are the main deferred state-machine runners; `rds_addr_cmp()` orders IPv6 addresses.
- Dependencies: transport `conn_path_connect` and `recv_path` callbacks, global sysctl variables, path-state transitions, workqueue APIs.
- Integration role: serializes RDS connection management outside interrupt/callback context. TCP-specific logic plugs into this via transport hooks and address-ordering checks.
- Risks: single-thread workqueue simplifies ordering but can serialize unrelated connections; reconnect suppression for TCP when local address is greater is a hard policy dependency for duel avoidance.
- Study notes: send/recv workers interpret only `-EAGAIN` and `-ENOMEM` as retry-worthy.
