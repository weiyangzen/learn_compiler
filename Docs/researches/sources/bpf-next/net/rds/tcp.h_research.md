# Research: sources/bpf-next/net/rds/tcp.h

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/tcp.h`
- Purpose: internal interface for the RDS TCP transport.
- Important symbols/configuration: `struct rds_tcp_net` stores per-net listen socket, accepted socket staging, work item, and sysctl data; `struct rds_tcp_connection` stores socket callback originals, in-progress incoming assembly, transport work items, and ACK-tracking fields; `struct rds_tcp_statistics` names TCP-specific per-CPU counters.
- Dependencies: included by all RDS TCP source files; assumes types from `rds.h`, TCP, and generic networking headers.
- Integration role: shared ABI between TCP transport compilation units; defines which helpers each submodule exports.
- Risks: fields like `t_sock`, `t_tinc`, and callback pointers are touched from several concurrent paths and require the locking contracts described in comments.
- Study notes: `t_last_sent_nxt`, `t_last_expected_una`, and `t_last_seen_una` are central to TCP ACK-to-RDS message completion mapping.
