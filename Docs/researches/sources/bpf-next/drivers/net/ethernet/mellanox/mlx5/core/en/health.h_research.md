# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.h`
- Purpose: declarations for mlx5e health/reporter helpers and a small CQE-syndrome predicate.
- Key symbols: `cqe_syndrome_needs_recover`, reporter function prototypes, `MLX5E_REPORTER_PER_Q_MAX_LEN`, `struct mlx5e_err_ctx`, dump/recovery APIs.
- Dependencies/integration: shared by reporter and queue-management code; pulls in `diag/rsc_dump.h` for queue/resource dumping.
- Risks/study notes: `mlx5e_err_ctx` formalizes a recover/dump callback pair, showing the reporter layer expects per-error-type custom recovery and dump logic.
