# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.c`
- `Purpose:` Implements TX queue selection policy (`ndo_select_queue`) across regular queues, multi-TC UP mapping, PTP queues, and optional HTB class offload.
- `Key symbols:` `struct mlx5e_selq_params`, `mlx5e_selq_init()/cleanup()/prepare_params()/prepare_htb()/apply()`, `mlx5e_select_queue()`, `mlx5e_select_ptpsq()`, `mlx5e_select_htb_queue()`.
- `Dependencies / integration:` Uses RCU to swap active queue-selection parameters without blocking datapath readers; integrates with DCB trust state, VLAN priority, PTP SQ enablement, and HTB queue mapping.
- `Risks / study notes:` `mlx5e_selq_cleanup()` intentionally swaps in `NULL`/freed state via `mlx5e_selq_apply()` after marking prepared; the surrounding comments imply this supports teardown edge cases, but it is subtle. Queue normalization helpers are critical because `netdev_pick_tx()` can return special-queue indices.
