# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.c`
- Purpose: implements mlx5 MACsec flow steering for TX, RX, and optional RoCE traffic, including flow-table lifecycle, SA rule install/remove, fs_id bookkeeping, and packet reformat/metadata actions.
- Key symbols: `struct mlx5_macsec_fs`, `mlx5_macsec_tx/rx`, `mlx5_macsec_tables`, `mlx5_fs_id`; entry points are `mlx5_macsec_fs_init/cleanup`, `mlx5_macsec_fs_add_rule/del_rule`, `mlx5_macsec_add_roce_rule`, `mlx5_macsec_del_roce_rule`, stats helpers.
- Configuration/details: hard-coded table levels/group sizes (`TX_*`, `RX_*`, `RDMA_*`), sectag constants, `RX_NUM_OF_RULES_PER_SA == 2`, `MLX5_MACSEC_NUM_OF_SUPPORTED_INTERFACES` usage via `ida_alloc_range`, TX SCI->fs_id hash and RX fs_id->state hash.
- Dependencies/integration: depends heavily on mlx5 flow steering APIs (`mlx5_create_flow_table`, groups, rules, counters, modify headers, reformat objects), Linux MACsec types (`struct macsec_context`, `macsec_secy`), RoCE namespaces, notifier chain `mdev->macsec_nh`, and xarray/rhashtable/refcount infrastructure.
- Risks: complex multi-stage cleanup paths; refcounted FT lifetime must match per-rule lifetime; RX/TX `macsec_devices_list` is initialized only in TX init here, so call ordering matters; RX no-SCI rule is conditioned on SCI port bits matching `MACSEC_PORT_ES`; RoCE paths add cross-domain metadata dependencies that are easy to break if register usage changes.
- Study notes: follow the flow as `*_init` -> `*_ft_get/create` -> `*_add_rule` -> notifier -> `*_del_rule`; note how RX writes fs_id into `metadata_reg_b/c_5` and TX matches on `metadata_reg_a`; this file is the steering/control-plane side, not crypto object creation.
