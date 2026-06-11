# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr_ste_v1.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5_ifc_dr_ste_v1.h`
- Purpose: v1-specific hardware bitfield layout header for steering entries and actions.
- Important symbols: `MLX5_MODIFY_HEADER_V1_QW_OFFSET`; `mlx5_ifc_ste_*_v1_bits` structs for single/double actions, match STEs, range STEs, and many v1 match-tag layouts.
- Dependencies: paired directly with `dr_ste_v1.c` through `MLX5_SET/GET/ADDR_OF`.
- Integration role: defines the exact wire format for v1 encode/decode helpers, including the special combined control/action/match entry structures.
- Risks: several closely related layouts differ only slightly (`remove_header_v1` vs `remove_header_size_v1`, `match_bwc_v1` vs `mask_and_match_v1` vs `match_ranges_v1`), so using the wrong struct macro would corrupt offsets.
- Study notes: `mlx5_ifc_ste_match_bwc_v1_bits` and `mlx5_ifc_ste_mask_and_match_v1_bits` explain why `prepare_for_postsend()` swaps tag and mask for common send utilities.
