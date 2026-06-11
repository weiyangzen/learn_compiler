# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rep.c

Source group: `group-002561-c2aedb99ccb5`
Grouped report: `Docs/researches/groups/group-002561-c2aedb99ccb5_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_rep.c`
- Purpose: Ethernet e-switch representor implementation. It layers representor-specific netdev/profile behavior on top of common `mlx5e` infrastructure for uplink and non-uplink vports.
- Important symbols:
  - Profiles: `mlx5e_rep_profile` for VF/ordinary reps, `mlx5e_uplink_rep_profile` for the uplink representor.
  - Netdev ops: `mlx5e_netdev_ops_rep` with representor-specific open/close/stats/MTU/carrier/TC hooks.
  - Representor load/unload: `mlx5e_vport_rep_load`, `mlx5e_vport_rep_unload`, with uplink using profile-switch on an existing netdev and VF reps creating a new netdev.
  - RX steering objects: `mlx5e_create_rep_ttc_table`, `mlx5e_create_rep_root_ft`, `mlx5e_create_rep_vport_rx_rule`.
  - TX forwarding/reinject rules: `mlx5e_add_sqs_fwd_rules`, `mlx5e_sqs2vport_start/stop`, `mlx5e_rep_activate_channels`, `mlx5e_rep_deactivate_channels`.
  - E-switch registration: `rep_ops`, `mlx5e_rep_probe`, `mlx5e_rep_remove`.
- Configuration and behavior:
  - Uplink and VF representors diverge materially:
    - Uplink rep reuses the main uplink netdev, switches to a different profile, enables more stats/features, and listens for async port-affinity / multipath-e-switch events.
    - VF reps allocate their own netdev and use a smaller feature surface (`max_tc = 1`, immutable namespace, simplified root FT handling).
  - Stats are split between common software channel stats and vport hardware counters queried from eswitch/vport command interfaces.
  - Offload flow tables are constructed differently for uplink versus non-uplink reps: uplink gets a dedicated root FT in the offloads namespace; non-uplink reps chain straight to their TTC table.
- Dependencies:
  - Built around e-switch APIs (`mlx5_eswitch_*`), representor registration, flow tables/rules, devcom peer iteration, tc representor modules, bridge/neigh support, and devlink health reporting.
  - Reuses core mlx5e channel/RQ/SQ/open/close/stats helpers from `en_main.c`.
- Integration role:
  - This file is the glue between e-switch control-plane objects (`mlx5_eswitch_rep`) and `mlx5e`’s generic queue/netdev machinery.
  - Channel activation adds send-to-vport rules for SQs so representor TX traffic is reinjected correctly into the e-switch.
- Risks:
  - Peer rule management is stateful and cross-device: `xarray` entries keyed by peer `vhca_id` must stay in sync with pair/unpair events.
  - Uplink profile switching is delicate because it tries to preserve the uplink netdev identity while changing behavior underneath it.
  - RX steering teardown order matters: vport RX rule -> root FT -> TTC -> RX resources.
  - Error paths sometimes partially clean up shared state (`priv->fs`, `priv->rx_res`) instead of using a single symmetric teardown path.
- Study notes:
  - Distinguish “representor netdev management” from “representor datapath rules”; most file complexity is in the latter.
  - The uplink path is special almost everywhere: stats groups, notifier handling, q counters, devlink reporter coverage, tc support, and tunnel metadata rules.
  - `mlx5e_rep_get_stats()` reports representor hardware stats, while `mlx5e_rep_get_offload_stats()` exposes folded software CPU-hit stats.
