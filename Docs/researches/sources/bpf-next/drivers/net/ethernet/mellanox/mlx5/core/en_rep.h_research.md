# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rep.h

Source group: `group-002561-c2aedb99ccb5`
Grouped report: `Docs/researches/groups/group-002561-c2aedb99ccb5_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rep.h`
- Purpose: internal representor header defining representor-private state, neighbor/encap/decap bookkeeping, uplink-only helper state, and public representor helper declarations/stubs.
- Important symbols:
  - `struct mlx5e_rep_priv`: top-level representor private object attached through `rep->rep_data[REP_ETH].priv`; holds `netdev`, flow-table/rule handles, SQ forwarding state, TC hash table, devlink reporter, and uplink-only substate.
  - `struct mlx5_rep_uplink_priv`: uplink representor control plane for indirect block callbacks, tunnel entropy, unready flows, tunnel/encap mappings, post actions, CT, psample, bond support, internal ports, flow meters, action stats, and `mpesw_work`.
  - Neighbor and tunnel objects: `mlx5e_neigh_update_table`, `mlx5e_neigh_hash_entry`, `mlx5e_encap_entry`, `mlx5e_decap_entry`, `mlx5e_mpls_info`.
  - SQ forwarding structs: `mlx5e_rep_sq`, `mlx5e_rep_sq_peer`.
  - Inline helpers: `mlx5e_rep_to_rep_priv()`, `mlx5e_eswitch_rep()`, `mlx5e_is_vport_rep()`.
- Configuration/dependencies:
  - Entire representor API is conditional on `CONFIG_MLX5_ESWITCH`; the header provides real declarations when enabled and no-op/false stubs otherwise.
  - Depends on core mlx5e types from `en.h`, eswitch types, tunnel metadata (`ip_tunnels.h`), `rhashtable`, mutexes, and port tunnel support.
- Integration role:
  - Shared contract between representor core, TC/neigh/bridge helpers, and common NIC code.
  - `mlx5e_is_vport_rep(priv)` is the key common-code discriminator: representor presence is modeled by `priv->ppriv` rather than a separate netdev type field.
- Risks:
  - Several objects have explicit lifetime machinery (`refcount_t`, `rcu_head`, `completion`, linked lists under locks); misuse would create hard-to-debug teardown races.
  - Stubbed no-op variants under `!CONFIG_MLX5_ESWITCH` mean callers must tolerate features silently disappearing at build time.
- Study notes:
  - This header is the best map of representor state ownership: `rep` owns `mlx5e_rep_priv`; `mlx5e_rep_priv` points back to `netdev`; `priv->ppriv` links common `mlx5e_priv` to representor-specific state.
  - Encap/decap entries are modeled as asynchronous resources with readiness completions, which explains many deferred/offload workflows in representor TC code.
