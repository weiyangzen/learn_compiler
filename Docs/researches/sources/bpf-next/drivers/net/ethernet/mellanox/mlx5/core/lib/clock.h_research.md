# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/clock.h`
- Purpose: public clock/PPS data structures plus inline timestamp conversion helpers and feature-gated entry points.
- Key symbols: `struct mlx5_pps`, `struct mlx5_timer`, `struct mlx5_clock`; `mlx5_is_real_time_rq()/sq()` read timestamp format caps; `mlx5_timecounter_cyc2time()` converts device cycles under seqlock; `REAL_TIME_TO_NS` and `mlx5_real_time_cyc2time()` decode split seconds/nanoseconds format.
- Dependencies/integration/risks: all substantive APIs are gated by `CONFIG_PTP_1588_CLOCK`; callers in non-PTP builds get inert stubs, so code using `mdev->clock` must tolerate a dummy/null behavior model.
