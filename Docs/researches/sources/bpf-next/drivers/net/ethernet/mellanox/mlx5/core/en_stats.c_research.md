# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_stats.c

Source group: `group-002562-412f2ee692cb`
Grouped report: `Docs/researches/groups/group-002562-412f2ee692cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_stats.c`
- Purpose: stats aggregation/export implementation for mlx5e. It defines stat groups, updates software and hardware-backed counters, and fills ethtool/uAPI-facing arrays and typed stats structures.
- Important symbols/configuration:
  - Generic framework: `mlx5e_stats_total_num`, `mlx5e_stats_update`, `mlx5e_stats_update_ndo_stats`, `mlx5e_stats_fill`, `mlx5e_stats_fill_strings`.
  - Group interface is macro-driven (`MLX5E_DECLARE_STATS_GRP_OP_*`, `MLX5E_DEFINE_STATS_GRP`) and instantiated for groups like `sw`, `qcnt`, `vport`, `802_3`, `phy`, `pcie`, `channels`, `ptp`, `qos`.
  - Software aggregation:
    - descriptor tables such as `sw_stats_desc`, `rq_stats_desc`, `sq_stats_desc`, etc.
    - reducers like `mlx5e_stats_grp_sw_update_stats_rq_stats`, `_sq`, `_xdpsq`, `_xskrq`, `_ptp`, `_qos`.
    - page-pool sampling via `mlx5e_stats_update_stats_rq_page_pool`.
  - Hardware register readers:
    - q counters via `query_q_counter`.
    - vNIC/vport stats via `query_vnic_env` / `query_vport_counter`.
    - port/PHY/FEC/per-priority/per-TC stats via `PPCNT`, `PMLP`, `PPHCR`.
    - PCIe stats via `MPCNT`.
  - Exposed typed helpers: `mlx5e_stats_pause_get`, `mlx5e_stats_eth_phy_get`, `mlx5e_stats_eth_mac_get`, `mlx5e_stats_eth_ctrl_get`, `mlx5e_stats_rmon_get`, `mlx5e_stats_ts_get`, `mlx5e_stats_fec_get`, `mlx5e_get_link_ext_stats`.
  - Final NIC group ordering: `mlx5e_nic_stats_grps[]`; comment notes update order is reverse of listing order.
- Dependencies:
  - `en_stats.h` descriptors/macros and `priv->profile->stats_grps`.
  - mlx5 command/register access helpers (`mlx5_cmd_exec_inout`, `mlx5_core_access_reg`, `MLX5_SET/GET`).
  - Optional feature gates: TLS, IPsec, MACsec, ARFS, PTP, QoS, page-pool stats, PCIe/PHY/FEC capabilities.
- Integration role:
  - Central source for ethtool stats naming/value layout and for typed ethtool statistics APIs.
  - Bridges per-channel/per-queue live counters into snapshot-style aggregated `priv->stats.*`.
  - Honors capability bits so only supported hardware counters are exposed.
- Risks:
  - String/value ordering must stay exactly aligned across `get_num_stats`, `fill_strings`, and `fill_stats` for every group.
  - Capability-dependent counters alter group sizes dynamically; any mismatch can break ethtool array indexing.
  - Several snapshots use lockless reads plus `barrier()`/`READ_ONCE`/`smp_load_acquire`; incorrect changes risk torn or stale cross-CPU views.
  - The `mlx5_sd_for_each_dev(i, ...)` usage in `q_counter_any()` and `qcnt` update logic is easy to misread because `i` is also used as an array index.
  - Hardware register reads silently no-op on unsupported capabilities or command failures, so missing counters may look like zeros rather than hard errors.
- Study notes:
  - The file is best understood as two layers: a generic “stats group” framework, then many concrete descriptor/update blocks.
  - `sw` group is the most relevant companion to `en_rx.c`: RX/TX datapath functions increment per-channel stats, and this file folds them into global software counters.
  - Reverse update order matters because some higher-level groups depend on previously refreshed underlying state.
