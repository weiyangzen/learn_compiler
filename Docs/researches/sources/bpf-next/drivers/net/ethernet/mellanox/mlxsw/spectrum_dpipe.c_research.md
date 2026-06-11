# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.c`
- Purpose: devlink dpipe exposure for selected router pipeline tables: ERIF, IPv4 host, IPv6 host, and adjacency.
- Important symbols/configuration:
  - Defines custom metadata header `mlxsw_meta` with fields like `erif_port`, `l3_forward`, `adj_index`, `adj_hash_index`.
  - Registers devlink headers in `mlxsw_sp_dpipe_init()`, then per-table ops with match/action/entry dump callbacks.
  - Table names come from `spectrum_dpipe.h`: `mlxsw_erif`, `mlxsw_host4`, `mlxsw_host6`, `mlxsw_adj`.
- Table roles:
  - ERIF table enumerates routed interfaces and optional egress RIF counters.
  - HOST4/HOST6 tables dump neighbor-host entries keyed by `{RIF, DIP}` with destination MAC action and optional neighbor counters.
  - ADJ table dumps nexthop adjacency programming keyed by adjacency metadata and actioning DMAC / ERIF.
- Dependencies:
  - Router-layer iterators and accessors from `spectrum_router.h` (`mlxsw_sp_rif_*`, `mlxsw_sp_neigh_*`, `mlxsw_sp_nexthop_*`).
  - Devlink dpipe APIs for headers, tables, dump contexts, actions, and matches.
  - Uses `router->lock` for stable dumps and counter toggling.
- Integration role:
  - Read-mostly introspection surface for devlink users; counter enable/disable callbacks also trigger hardware counter allocation/update for RIFs, neighbors, and nexthops.
- Risks / study notes:
  - Entry dump code handles `-EMSGSIZE` by chunking and restarting; the skip/count bookkeeping is subtle, especially for nested neighbor iteration.
  - Allocation of `devlink_dpipe_value.value` buffers is manual; cleanup relies on `devlink_dpipe_entry_clear()`.
  - Several dump paths ignore `counters_enabled` when filling entries, but still query counters opportunistically.
