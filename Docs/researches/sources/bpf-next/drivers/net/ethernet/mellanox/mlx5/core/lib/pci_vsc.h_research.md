# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.h`
- Purpose: public internal interface for VSC helpers.
- Key symbols: `enum mlx5_vsc_state`, `MLX5_VSC_SPACE_SCAN_CRSPACE`, declarations for gateway ops, `mlx5_vsc_accessible()`.
- Dependencies/integration: `mlx5_vsc_accessible()` is just `!!dev->vsc_addr`.
- Risks: accessible only means a vendor capability offset was found, not that every operation will succeed.
- Study notes: consumers should guard VSC operations with `mlx5_vsc_accessible()` and gateway lock discipline.
