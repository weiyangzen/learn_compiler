# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_tcam.c`
- Purpose: central virtual-TCAM orchestrator. It manages ACL groups, virtual regions/chunks/entries, region allocation, port binding, rehash/migration, and profile-specific glue for flower and multicast-router ACL users.
- Important symbols: `mlxsw_sp_acl_tcam_priority_get()` inverts Linux priorities into hardware priorities; `mlxsw_sp_acl_tcam_group_*` manage `PAGT`/`PPBT`; `vgroup`/`vregion`/`vchunk`/`ventry` objects virtualize region sharing and per-priority chunking; delayed-work rehash migrates entire virtual regions between backing regions using hints from backend ops; `mlxsw_sp_acl_tcam_flower_ops` and `_mr_ops` expose profile implementations.
- Dependencies/integration: sits beneath `spectrum_acl.c` rulesets and above backend-specific region/chunk/entry ops from the active TCAM implementation; uses AFK key-info selection, devlink runtime param registration, and backend rehash hints/action replace support.
- Risks: vregion splitting when a new priority needs a superset key layout is explicitly unsupported and returns `-EOPNOTSUPP`; rehash rollback is complex and can continue asynchronously after failure; MR profile preallocates a chunk up front because the multicast-router group ID must exist before routes are added.
- Study notes: this file is the best map of the ACL architecture. Start with profile ops, then trace `ruleset_add -> vgroup -> vregion -> vchunk -> ventry -> backend entry add`. The rehash path is separate and only active for backends that supply hints.
