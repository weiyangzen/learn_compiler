# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.c`
- Periodically exports per-channel RX/TX byte/packet counters to a Hyper-V VHCA agent. The payload element is `struct mlx5e_hv_vhca_per_ring_stats`; `mlx5e_hv_vhca_stats_work` fills a preallocated buffer and writes it with `mlx5_hv_vhca_agent_write`.
- Control path comes from `mlx5e_hv_vhca_stats_control`, which sets protocol `version`, ring count, and update cadence (`command==0` stops, `0xFFFF` means one-shot, otherwise `command*100ms`). Depends on `lib/hv_vhca.h`/`lib/hv.h`, delayed work, and `priv->channel_stats`. Risks: no rescheduling on write failure, buffer length correctness depends on `stats_nch`, and creation silently no-ops on allocation/agent failure except warning.
