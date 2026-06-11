# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.h`
- Purpose: declares the HWS “definer” model that maps flow match fields into hardware selector/tag layouts. It sets selector budgets (`DW_SELECTORS*`, `BYTE_SELECTORS*`), enumerates every matchable field in `enum mlx5hws_definer_fname`, and defines definer kinds, criteria bits, and tunnel/protocol match flags.
- Important symbols/config: `struct mlx5hws_definer_fc` is the key field-copy descriptor with source/destination bit offsets, masks, field name, and tag/tag-mask writer callbacks; `struct mlx5hws_definer` stores selector arrays, mask, type, and object ID; cache structs provide refcounted reuse.
- Dependencies/integration: hardware-layout structs (`mlx5_ifc_definer_hl_*`) mirror PRM-visible header layouts and are consumed by matcher/definer code when building match tags and definers; exported APIs (`mlx5hws_definer_mt_init`, `mlx5hws_definer_calc_layout`, `mlx5hws_definer_create_tag`, `mlx5hws_definer_compare`) are the matcher-facing entry points.
- Risks/study notes: this file is ABI-sensitive because many structs encode exact bit widths/order; outer/inner duplicates and tunnel-specific fields make selector pressure important; study `fname` enum + `mlx5hws_definer_fc` first, then the hardware layout structs, then the matcher calls into the definer API.
