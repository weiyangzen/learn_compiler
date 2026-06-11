# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.h`
Purpose: local IRQ-pool declarations and small helpers shared by PCI IRQ implementation.

Important symbols/configuration: naming limits (`MLX5_MAX_IRQ_NAME`, formatted name macro), `MLX5_EQ_REFS_PER_IRQ` refcount scaling, `struct mlx5_irq_pool` fields for xarray allocation range, thresholds, and per-CPU accounting.

Dependencies/integration: consumed by `pci_irq.c` and likely affinity/load-balancing code via opaque `struct mlx5_irq`.

Risks: `mlx5_irq_pool_is_sf_pool()` infers pool type from name prefix, so naming conventions are part of behavior.

Study notes: header exports only low-level allocation/refcount helpers; most policy remains in `pci_irq.c`.
