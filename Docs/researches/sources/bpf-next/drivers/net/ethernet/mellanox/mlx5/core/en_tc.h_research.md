# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tc.h

Source group: `group-002563-54ee1025d11a`
Grouped report: `Docs/researches/groups/group-002563-54ee1025d11a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_tc.h`
- Purpose: public/internal header for mlx5 TC offload types, constants, feature gates, and exported helpers.
- Important symbols/configuration:
  - Size macros: `NIC_FLOW_ATTR_SZ`, `ESW_FLOW_ATTR_SZ`, `ns_to_attr_sz(ns)`.
  - Core state structs: `mlx5e_tc_update_priv`, `mlx5_nic_flow_attr`, `mlx5_flow_attr`, `mlx5_rx_tun_attr`, tunnel mapping key structs.
  - Flag definitions: `MLX5_ATTR_FLAG_*` and `mlx5e_tc_attr_flags_skip()`.
  - Tunnel ID bit layout: `TUNNEL_INFO_BITS`, `ENC_OPTS_BITS`, `TUNNEL_ID_MASK`.
  - TC flag bit namespace: `MLX5_TC_FLAG(INGRESS|EGRESS|NIC_OFFLOAD|ESW_OFFLOAD|FT_OFFLOAD)`.
  - Register mapping interface: `enum mlx5e_tc_attr_to_reg`, `struct mlx5e_tc_attr_to_reg_mapping`, `MLX5_REG_MAPPING_*` macros.
- Dependencies:
  - Pulls in `en.h`, `eswitch.h`, CT/tunnel/internal-port/meter headers, and Linux TC headers.
  - Most declarations are enabled only under `CONFIG_MLX5_ESWITCH` and/or `CONFIG_MLX5_CLS_ACT`.
- Integration role:
  - Defines the contract used by `en_tc.c` plus other mlx5 modules that need TC attach/detach, tunnel restore, action-miss mapping, offloaded NIC rule insertion, or block callbacks.
  - Provides stubs when features are disabled, so callers can compile without complex ifdefs.
- Risks:
  - `struct mlx5_flow_attr` is a packed hub for many subsystems; changes here ripple widely.
  - Flex-array union at the end means callers must respect namespace-specific sizing via `mlx5_alloc_flow_attr()` / `ns_to_attr_sz()`.
  - Compile-time feature guards materially change available behavior and exported semantics.
- Study notes:
  - Start with `mlx5_flow_attr`; it explains most fields manipulated in `en_tc.c`.
  - The register mapping enum/macros are key for understanding restore metadata handling.
