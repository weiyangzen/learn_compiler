# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/crdump.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/crdump.c`
- Purpose: enables and collects CR-space dumps through the VSC gateway for device diagnostics.
- Key symbols: `mlx5_crdump_enable/disable`, `mlx5_crdump_collect`, internal `mlx5_crdump_fill`; sentinel `BAD_ACCESS` pre-fills unread data.
- Dependencies/integration: depends on PF/VSC accessibility checks, VSC gateway locking, SW reset semaphore coordination, and `dev->priv.health.crdump_size`.
- Risks/study notes: collection is serialized against SW reset by semaphore use; unsupported space is silently treated as non-fatal during enable; partial reads are treated as invalid dumps.
