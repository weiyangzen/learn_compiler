# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_rx.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_rx.c`
- `Purpose:` RX-side `devlink_health_reporter` implementation for mlx5e; handles RX timeouts, RQ/ICOSQ error CQEs, diagnostics, and resource dumps.
- `Key symbols:` `mlx5e_rx_reporter_err_icosq_cqe_recover()`, `mlx5e_rx_reporter_err_rq_cqe_recover()`, `mlx5e_rx_reporter_timeout_recover()`, `mlx5e_rx_reporter_diagnose()`, `mlx5e_reporter_rx_timeout()/rq_cqe_err()/icosq_cqe_err()`, `mlx5_rx_reporter_ops`. `rq_sw_state_type_name[]` is compile-time checked against `MLX5E_NUM_RQ_STATES`.
- `Dependencies / integration:` Builds devlink fmsg output via helpers from `health.h`; touches RQ/SQ/CQ/EQ/PTP/RSS state, RX resources (`mlx5e_rx_res_*`), and uses core FW queries like `mlx5_core_query_rq/sq_state`. Recovery paths synchronize with channel open/close using `netdev_trylock`, `state_lock`, and `icosq_recovery_lock`.
- `Risks / study notes:` Recovery is stateful and lock-sensitive; failure paths clear `RECOVERING` bits manually, so mismatched transitions are a likely bug surface. Diagnostics intentionally include both SW and HW queue state plus resource dumps; this file is a good entry point for RX fault handling semantics.
