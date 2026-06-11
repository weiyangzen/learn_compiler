# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/events.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/events.h`
- Purpose: small event API for port-module status/error accounting and generic event notification.
- Key symbols: status/error enums, masks, `struct mlx5_pme_stats`, `mlx5_get_pme_stats()`, and `mlx5_notifier_call_chain()`.
- Dependencies/integration/risks: consumers like LAG MP/MPESW use `mlx5_notifier_call_chain()` to signal device-local event listeners; this header only exposes the contract, not registration/dispatch internals.
