# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_dcbnl.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_dcbnl.c`
- Purpose: DCB/ETS/PFC/DCBX userspace control implementation for mlx5e, including IEEE and CEE interfaces, DSCP trust/app mapping, port buffer management, and inline-mode interactions.
- Important symbols:
  - IEEE ops: `mlx5e_dcbnl_ieee_getets/setets`, `getpfc/setpfc`, `getmaxrate/setmaxrate`, `setapp/delapp`.
  - CEE compatibility ops: `setall`, `getstate`, `getpermhwaddr`, `set/getpgtccfgtx`, `set/getpfccfg`, etc.
  - Trust/DSCP helpers: `mlx5e_set_trust_state()`, `mlx5e_set_dscp2prio()`, `mlx5e_trust_initialize()`.
  - Initialization: `mlx5e_dcbnl_build_netdev()`, `mlx5e_dcbnl_initialize()`, `mlx5e_dcbnl_init_app()`, `mlx5e_dcbnl_delete_app()`.
- Dependencies:
  - mlx5 port QoS/DCBX/buffer registers and helper routines.
  - netdev DCBNL ops, IEEE/CEE structs, device capability queries.
  - `mlx5e_safe_switch_params()` to reconfigure channels when trust-state changes require different TX inline mode.
- Integration role:
  - Exposes `netdev->dcbnl_ops`.
  - Couples user-facing QoS configuration with device HW programming and, for trust state, with mlx5e channel parameter recalculation.
- Risks:
  - Some trust-state changes trigger full parameter switching/reset behavior; DCB changes are not purely register writes.
  - ETS zero-bandwidth handling is special-cased by remapping groups and synthesized bandwidth values; reporting and programming semantics differ intentionally.
  - DSCP app programming assumes DSCP-trust mode and keeps an internal `dscp_app_cnt` shadow state that must stay aligned with hardware.
- Study notes:
  - `MLX5_DSCP_SUPPORTED()` requires multiple qcam capabilities, not just one top-level flag.
  - This file is heavy on policy translation: userspace-visible DCB abstractions are normalized into the device’s group/bandwidth model.
