# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.c`
Purpose: MSI-X/IRQ pool manager for PF/VF/SF devices. It allocates vectors, names them, attaches notifier chains, handles affinity/rmap integration, and builds per-device IRQ pools.

Important symbols/configuration: `struct mlx5_irq` wraps one virq plus refcount/notifier/cpumask; `struct mlx5_irq_pool` is the allocation domain; constants partition vectors between PF completion/control and SF control/completion pools; dynamic MSI-X support changes behavior substantially (`pci_msix_can_alloc_dyn()`).

Dependencies/integration: ties into PCI MSI-X APIs, `mlx5_irq_affinity_*`, EQ rmap support, SF awareness (`mlx5_core_is_sf()`), vport capability commands for dynamic VF MSI-X sizing, and parent/child IRQ-table sharing for SFs.

Risks: shutdown paths intentionally separate “free system IRQ resources” from “destroy mlx5 IRQ objects”, so callers must pick the right API; refcounting is mutex-protected but misbalanced `attach/detach` would leak or prematurely free virqs; pool sizing depends on CPU count, EQ caps, PCI limits, and SF counts, so vector exhaustion is expected in some configs.

Study notes: control IRQ allocation is special-cased to vector 0 for PF/VF pools; `mlx5_irq_request_vector()` adds completion offset unless only one IRQ exists; `mlx5_irq_table_create()` first allocates PCI vectors, then slices them into pools, with fallback to PF pools if SF-specific pools are absent.
