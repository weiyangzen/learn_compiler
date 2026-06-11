# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr.h`
- Purpose: hardware interface layout header defining steering entry and action bitfield structs for generic DR and v3 action formats.
- Important symbols: `MLX5DR_STE_LU_TYPE_DONT_CARE`; many `struct mlx5_ifc_*_bits` layouts for STE headers, match formats, flex parsers, modify/copy/set actions, ASO action, and v3 header insert/remove actions; `MLX5DR_ASO_FLOW_METER_NUM_PER_OBJ`.
- Dependencies: consumed through `MLX5_SET/GET/ADDR_OF` macros in steering code; no function bodies here.
- Integration role: ABI source of truth for hardware field packing. Higher-level steering code writes raw bytes by naming these fields.
- Risks: field widths/order are hardware contracts; mismatches break device programming silently. This file mixes older generic steering layouts and v3-specific action layouts, so callers must choose the correct struct name.
- Study notes: useful as the bit-level reference when reading `dr_ste_v1.c`/`dr_ste_v3.c`; the struct names usually mirror the helper that writes them.
