# Research: sources/bpf-next/include/net/rps.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rps.h`
- Purpose: Runtime Packet Steering / Receive Flow Steering definitions and inline helpers.
- Important symbols: `struct rps_map`, `struct rps_dev_flow`, `struct rps_sock_flow_table`, `rps_record_sock_flow`, `sock_rps_record_flow[_hash]`, `sock_rps_delete_flow`, queue tail/head helpers, and static keys `rps_needed`/`rfs_needed`.
- Dependencies: socket core, `net_hotdata`, static keys, `rps-types.h`, optional `CONFIG_RPS` / `CONFIG_RFS_ACCEL`.
- Integration role: records application CPU affinity for flows and supports steering RX processing or hardware flow filters accordingly.
- Risks/study notes: helpers rely on relaxed hints rather than strict CPU pinning; many operations use `READ_ONCE/WRITE_ONCE` with RCU; without `CONFIG_RPS` most helpers reduce to trivial stubs.
