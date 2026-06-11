# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.c`
- `Purpose:` Top-level RX resource manager: owns default/additional RSS contexts, per-channel direct RQTs/TIRs, optional PTP direct TIR/RQT, and packet-merge state.
- `Key symbols:` `struct mlx5e_rx_res`, `mlx5e_rx_res_create()/destroy()`, `mlx5e_rx_res_channels_activate()/deactivate()`, `mlx5e_rx_res_rss_*`, `mlx5e_rx_res_packet_merge_set_param()`, `mlx5e_rx_res_tls_tir_create()`.
- `Dependencies / integration:` Uses `rss.c`, `rqt.c`, TIR builders, channel query helpers (`mlx5e_channels_get_*_rqn`), and feature flags such as `INNER_FT`, `PTP`, `MULTI_VHCA`, `SELF_LB_BLOCK`.
- `Risks / study notes:` Activation order matters: populate `rss_rqns`, enable RSS, then redirect per-channel direct RQTs. Multi-vHCA mode threads `vhca_ids` through all RQT operations; packet-merge updates are protected by `pkt_merge_param_sem` because TIR creation/modification reads that state concurrently.
