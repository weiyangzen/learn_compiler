# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mlx4_stats.h

Source group: `group-002551-339d17455b76`
Grouped report: `Docs/researches/groups/group-002551-339d17455b76_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/mlx4_stats.h`
- Purpose: compact statistics schema header for mlx4 Ethernet, defining grouped software/hardware counter structs and aggregate size/index macros used for stats export and bitmap selection.
- Important symbols/configuration: `struct mlx4_en_pkt_stats`, `mlx4_en_counter_stats`, `mlx4_en_port_stats`, `mlx4_en_xdp_stats`, `mlx4_en_phy_stats`, `mlx4_en_flow_stats_rx`, `mlx4_en_flow_stats_tx`; totals like `NUM_PKT_STATS`, `NUM_PORT_STATS`, `NUM_FLOW_STATS`, `NUM_ALL_STATS`; mailbox layout `mlx4_en_stat_out_flow_control_mbox`; index helpers such as `FLOW_PRIORITY_STATS_IDX_RX_FRAMES`.
- Dependencies: only standard integer/endianness types are visible here, but the macros assume consumers know `struct net_device_stats` and the statistics bitmap machinery declared in `mlx4_en.h`.
- Integration role: shared layout contract for Ethernet stats collection/reporting. It lets the Ethernet driver compose software-maintained stats, PF counters, flow-control mailbox results, XDP counters, and PHY counters into a flat indexed view.
- Risks: the numbered `NUM_*` macros are manual and must stay synchronized with struct field counts; index math like `FLOW_PRIORITY_STATS_IDX_*` is brittle if any struct changes without updating constants.
- Study notes: treat this as metadata rather than logic. When reviewing stats code elsewhere, verify every field addition updates the matching `NUM_*` constant and aggregate offsets.
