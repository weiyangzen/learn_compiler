# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.h`
- Purpose: declarations and state for MPESW mode.
- Key symbols: `struct lag_mpesw` stores per-port metadata IDs; `enum mpesw_op` distinguishes async enable/disable; `struct mlx5_mpesw_work_st` is the queued operation with completion/result.
- Dependencies/integration/risks: ESWITCH-gated APIs expose `mlx5_lag_mpesw_enable/disable`, mode check, mirred filtering, and port-change speed-update handlers; non-eswitch builds stub out only a subset, so callers still use visible APIs but get inert behavior.
