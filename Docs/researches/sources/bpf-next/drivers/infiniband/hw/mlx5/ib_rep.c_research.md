# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.c`
- Purpose: representor-side RDMA device management for eswitch vports, including shared-FDB/LAG cases where one IB device may front multiple representor ports.
- Important symbols: `mlx5_ib_vport_rep_load()` is the main load path; `mlx5_ib_set_vport_rep()` binds a vport representor to an existing IB device port and sets the matching netdev; `mlx5_ib_take_transport()/release_transport()` re-root RDMA transport flow tables across peer eswitches.
- Shared-FDB behavior: calculates composite `num_ports` and `vport_index` across peers, creates a fresh `mlx5_ib_dev` only for the uplink/raw-eth profile case, and otherwise attaches representors to an existing master device. Peer representor registration is replayed via `mlx5_ib_register_peer_vport_reps()`.
- Dependencies/integration: depends on eswitch/lag helpers (`mlx5_eswitch_*`, `mlx5_lag_*`), `raw_eth_profile` and `__mlx5_ib_add/__mlx5_ib_remove` from `main.c`, and auxiliary bus registration via `mlx5r_rep_driver`.
- Risks: indexing logic across peers is subtle and sensitive to `mpesw`/master ordering; transport ownership handoff has rollback but partial registration/unregistration paths remain easy to get wrong. `mlx5_ib_vport_rep_unload()` assumes correct `rep->rep_data[REP_IB].priv` identity and must map back to the right port index in shared-FDB mode.
- Study notes: this file is the bridge between core RDMA device lifetime and switchdev/eswitch topology; `create_flow_rule_vport_sq()` is the per-SQ hook used later by raw packet SQ steering.
