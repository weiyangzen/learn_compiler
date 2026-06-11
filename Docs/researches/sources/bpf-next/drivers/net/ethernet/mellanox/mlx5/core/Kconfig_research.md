# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/Kconfig

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/Kconfig`
- Purpose: Kconfig surface for `mlx5` core, Ethernet, steering, acceleration, subfunction, DPLL, and related optional features.
- Important symbols/configuration: `MLX5_CORE` is the root tristate and selects `AUXILIARY_BUS` and `NET_DEVLINK`. `MLX5_CORE_EN` gates Ethernet support and selects `PAGE_POOL`, `PAGE_POOL_STATS`, and `DIMLIB`. Major feature toggles include `MLX5_ESWITCH`, `MLX5_CLS_ACT`, `MLX5_TC_CT`, `MLX5_TC_SAMPLE`, `MLX5_SW_STEERING`, `MLX5_HW_STEERING`, `MLX5_SF`, `MLX5_DPLL`, and crypto/offload options (`MACSEC`, `IPSEC`, `TLS`, `PSP`).
- Dependencies: many options are tied to generic kernel subsystems (`NET_SWITCHDEV`, `NET_CLS_ACT`, `NF_FLOW_TABLE`, `TLS_DEVICE`, `MACSEC`, `DCB`, `BRIDGE`, `DPLL`, etc.), so build composition is heavily feature-matrix driven.
- Integration role: controls which source subsets in `core/Makefile` become part of `mlx5_core.o` or separate modules and therefore materially shapes runtime capabilities.
- Risks: several features default to `y`, so kernel configs may include large steering/offload surfaces unless explicitly trimmed. Some dependency expressions are designed to allow modular builds under mixed builtin/module configurations; misreading them can break linkability.
- Study notes: read this together with `core/Makefile`; Kconfig expresses policy and dependency legality, while the Makefile shows exact object-level inclusion.
