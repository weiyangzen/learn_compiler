# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.h`
- `Purpose:` Declares queue-selection state and helpers.
- `Key symbols:` `struct mlx5e_selq`, `mlx5e_txq_to_ch_ix()`, `mlx5e_txq_to_ch_ix_htb()`, public prepare/apply API.
- `Dependencies / integration:` Inline mapping helpers are used by `mlx5e_select_queue()` to normalize `netdev_pick_tx()` results.
- `Risks / study notes:` `mlx5e_txq_to_ch_ix_htb()` has a fast path for large HTB queue index ranges using modulus; behavior differs intentionally from the simple subtraction loop.
