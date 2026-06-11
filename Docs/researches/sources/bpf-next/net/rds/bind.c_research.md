# Research: sources/bpf-next/net/rds/bind.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/bind.c`
- Purpose: binding registry for RDS sockets using an rhashtable keyed by IPv6-or-v4mapped address, port, and scope ID.
- Important symbols: `bind_hash_table`, `__rds_create_bind_key()`, `rds_find_bound()`, `rds_add_bound()`, `rds_remove_bound()`, and the public socket op `rds_bind()`.
- Dependencies: `struct rds_sock` bound-key storage, transport capability checks (`laddr_check`, `rds_trans_get_preferred()`), RCU lookup, and IPv4/IPv6 address validation.
- Integration role: maps incoming traffic to sockets and enforces uniqueness of local RDS bindings across transports.
- Risks and study notes: link-local IPv6 scope handling is part of the key and must match connect-time scope rules; `rds_find_bound()` deliberately skips dead sockets even if they are still in the table during teardown; auto-port allocation skips `RDS_FLAG_PROBE_PORT`.
