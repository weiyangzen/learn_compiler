# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/devlink.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/devlink.c`
- Purpose: implements core devlink operations for mlx5: firmware flashing/info, reload, traps, and a large set of driverinit parameters.
- Key symbols: `mlx5_devlink_ops`; reload paths `mlx5_devlink_reload_down/up`; trap management (`mlx5_devlink_trap_*`, `mlx5_devlink_trap_report`); parameter registration/validation for RoCE, EQ sizes, ETH/RDMA/VNET enablement, hairpin sizes, doorbells, PCIe congestion thresholds, max MACs.
- Dependencies/integration: consumes firmware-reset helpers, eswitch QoS ops, SF manager hooks, `devl_params_register`, trap groups/traps, and `devlink_info_*`/`devlink_fmsg` APIs. Many defaults are derived from hardware caps and `mlx5_dev_is_lightweight()`.
- Risks/study notes: reload path has multiple policy checks (FW reset in progress, multiport slave, lightweight mode, FW activate support) and may warn rather than block on VF presence; parameter registration unwinds manually on error, so ordering is important; trap action changes are vetoable through a blocking notifier chain.
