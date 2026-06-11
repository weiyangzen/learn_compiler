# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_stats.h

Source group: `group-002562-412f2ee692cb`
Grouped report: `Docs/researches/groups/group-002562-412f2ee692cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_stats.h`
- Purpose: shared stats declarations for mlx5e. It defines descriptor macros, stats-group interfaces, concrete stats structs, and exported stats APIs used by `en_stats.c` and the rest of the driver.
- Important symbols/configuration:
  - Counter readers: `MLX5E_READ_CTR64_CPU/BE`, `MLX5E_READ_CTR32_CPU/BE`.
  - Descriptor formatters: `MLX5E_DECLARE_STAT`, RX/TX/XDP/XSK/PTP/QoS naming macros.
  - Group interface:
    - `struct mlx5e_stats_grp`
    - typedef `mlx5e_stats_grp_t`
    - macro families `MLX5E_DECLARE_STATS_GRP_OP_*`, `MLX5E_DEFINE_STATS_GRP`.
  - Concrete snapshots:
    - aggregate/global: `struct mlx5e_sw_stats`, `mlx5e_qcounter_stats`, `mlx5e_vnic_env_stats`, `mlx5e_vport_stats`, `mlx5e_pport_stats`, `mlx5e_pcie_stats`, `mlx5e_rep_stats`, `struct mlx5e_stats`.
    - per-queue/channel: `mlx5e_rq_stats`, `mlx5e_sq_stats`, `mlx5e_xdpsq_stats`, `mlx5e_ch_stats`, `mlx5e_ptp_cq_stats`.
  - Helpers/macros for hardware layout offsets: `VNIC_ENV_GET`, `VPORT_COUNTER_GET`, `PPORT_*_GET`, `PCIE_PERF_GET*`, `NUM_PPORT_PRIO`.
  - Exported APIs: stats fill/update functions plus typed ethtool stats getters.
- Dependencies:
  - Linux ethtool string sizing (`ETH_GSTRING_LEN`), kernel integer/byteorder helpers, and mlx5 register-field macros/types from included headers.
  - Many struct layouts are compile-time feature-dependent (`CONFIG_MLX5_EN_TLS`, `CONFIG_MLX5_EN_ARFS`), so consumers must match configuration.
- Integration role:
  - Serves as the ABI contract inside the driver for stat names, layout offsets, and per-group callbacks.
  - Keeps `en_stats.c` mostly table-driven by pairing struct field layout with descriptor arrays.
  - `mlx5e_stats_copy_rep_stats()` adapts representor-specific counters into generic `rtnl_link_stats64`.
- Risks:
  - Descriptor offsets rely on struct layout staying stable; adding/reordering fields without updating tables in `en_stats.c` breaks stat export silently.
  - Many stats structs are directly touched from datapath; cacheline annotations (`cqes ____cacheline_aligned_in_smp`) suggest performance sensitivity.
  - `struct mlx5e_sw_stats` contains `rx_mcast_packets`, but the visible `sw_stats_desc` excerpt in `en_stats.c` does not expose it; this kind of divergence is worth checking when auditing stats completeness.
- Study notes:
  - Read this header alongside `en_stats.c`: the header provides naming/layout machinery, while the `.c` file supplies descriptor tables and register queries.
  - The macroized group API is the key abstraction; every stats family plugs into the same `num_stats` / `fill_strings` / `fill_stats` / `update_stats` shape.
