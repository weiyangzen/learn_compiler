# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/irq_affinity.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/irq_affinity.c`
- Purpose: assigns/shared IRQ vectors to CPUs based on affinity masks and per-CPU load accounting.
- Important symbols: `cpu_get_least_loaded()`, `irq_pool_request_irq()`, `irq_pool_find_least_loaded()`, `mlx5_irq_affinity_request()`, and `mlx5_irq_affinity_irq_release()`.
- Dependencies: mlx5 IRQ pool abstraction (`mlx5_irq`, `mlx5_irq_pool`), xarray-backed IRQ indexing, PCI MSI-X vector helpers, cpumask APIs, and auxiliary device sysfs IRQ exposure for SF pools.
- Integration role: consumers request an IRQ for a desired affinity mask; the code either reuses a compatible least-loaded IRQ or allocates a new one, while updating per-CPU load counts and threshold-based diagnostics.
- Risks: affinity behavior differs between pool types; for SF pools mask matching is effectively subset-based sharing. CPU load tracking uses the first CPU in the final affinity mask and must be kept balanced on release. `cpu_get_least_loaded()` increments the selected CPU inline, while other paths separately call `cpu_get`, so callers must preserve those conventions.
- Study notes: the two thresholds matter: `min_threshold` decides reuse versus allocate-new, and `max_threshold` only emits overload debug messages.
