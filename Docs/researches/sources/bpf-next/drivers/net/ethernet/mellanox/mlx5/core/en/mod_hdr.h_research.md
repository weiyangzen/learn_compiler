# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.h`
- Defines the action container `struct mlx5e_tc_mod_hdr_acts`, helper macros for static action storage, and the table/attach APIs. `MLX5_MH_ACT_SZ` is ABI-relevant: every action is encoded as fixed-size hardware action bytes.
- The inline `mlx5e_mod_hdr_max_actions()` chooses the capability source by namespace (`FDB` vs NIC RX), which matters for offload limits and buffer expansion logic.
