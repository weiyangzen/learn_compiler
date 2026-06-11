# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_tx.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_tx.c`
- `Purpose:` TX-side health reporter for SQ timeout/error recovery, diagnostics, and queue dumps, including PTP TX SQ recovery.
- `Key symbols:` `mlx5e_tx_reporter_err_cqe_recover()`, `mlx5e_tx_reporter_timeout_recover()`, `mlx5e_tx_reporter_ptpsq_unhealthy_recover()`, `mlx5e_reporter_tx_err_cqe()/tx_timeout()/tx_ptpsq_unhealthy()`, `mlx5_tx_reporter_ops`. `sq_sw_state_type_name[]` is checked against `MLX5E_NUM_SQ_STATES`.
- `Dependencies / integration:` Uses `netdev_trylock()` for reopen-safe recovery, firmware SQ state queries, `mlx5e_health_sq_to_ready()`, channel reopen helpers, and PTP channel re-open paths. Devlink diagnose output walks all channels/TCs and optional PTP SQs.
- `Risks / study notes:` Timeout recovery can fall back from EQ recovery to full channel reopen, then mark SQ disabled on failure. `mlx5e_tx_timeout_ctx.status` is overloaded (`0`, `1`, or error), so callers must interpret it carefully.
