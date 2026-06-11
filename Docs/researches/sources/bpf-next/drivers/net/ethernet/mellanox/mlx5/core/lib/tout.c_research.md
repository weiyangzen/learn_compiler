# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.c`
- Purpose: stores driver timeout defaults, then optionally overrides them from firmware init-segment and DTOR register values.
- Key symbols: `struct mlx5_timeouts`, default table `tout_def_sw_val`, `mlx5_tout_init/cleanup`, `mlx5_tout_query_iseg`, `mlx5_tout_query_dtor`, `_mlx5_tout_ms`.
- Dependencies/integration: uses BAR-mapped init segment (`dev->iseg`), `MLX5_REG_DTOR`, `mlx5_core_access_reg`, and helper macros to decode timeout fields.
- Risks: FW-reported values silently override software defaults only when nonzero; timeout arithmetic adds dependent values in some cases (`fw_reset` includes PCI toggle, `pci_sync_update` includes teardown).
- Study notes: this file explains where `mlx5_tout_ms(dev, ...)` values in `main.c` come from.
