# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.h`
- Public PTP channel contract: main structs for metadata FIFO/map and `mlx5e_ptpsq`/`mlx5e_ptp`, lifecycle APIs, RX-FS management, and skb CB timestamp helpers.
- Inline helpers expose the hot-path conventions: which packets use PTP SQ (`mlx5e_use_ptpsq()`), how metadata IDs are queued/reused, and how skb control-buffer space is repurposed. Study note: CB layout assumptions are enforced with `BUILD_BUG_ON`.
