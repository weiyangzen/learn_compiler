# Research: sources/bpf-next/net/rds/rds.h

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/rds.h`
- Purpose: core RDS internal ABI: protocol constants, headers/extensions, connection/socket/message/MR/transport structs, flags, helper macros, and subsystem prototypes.
- Important symbols: `struct rds_connection`/`rds_conn_path`, `struct rds_message`, `struct rds_transport`, `struct rds_header`, RDMA cookie helpers, message flags, protocol/version constants, and inline state helpers like `rds_conn_up`.
- Dependencies/integration/risks: this is the cross-module contract for nearly every file here; `rds_single_path.h` overlays `c_path[0]` onto legacy field names; high-risk study areas are flag semantics, ownership/refcount rules, and transport callback expectations because mismatches propagate system-wide.
