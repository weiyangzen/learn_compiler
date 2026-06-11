# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.c`
- Purpose: thin Hyper-V config-space wrapper for block reads/writes and invalidate callback registration.
- Key symbols: `mlx5_hv_config_common()` enforces `HV_CONFIG_BLOCK_SIZE_MAX` block alignment/size, maps byte offsets to block IDs, and calls `hyperv_read_cfg_blk()` / `hyperv_write_cfg_blk()`; `mlx5_hv_register_invalidate()` and `mlx5_hv_unregister_invalidate()` proxy Hyper-V block-invalidate registration.
- Dependencies/integration/risks: active only with `CONFIG_PCI_HYPERV_INTERFACE`; code assumes all accesses are exact one-block operations, so higher layers must chunk larger payloads.
