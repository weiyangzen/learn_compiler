# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dev.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dev.c`
- Purpose: manages mlx5 auxiliary devices (eth, rdma, representors, vnet, dpll, fwctl, multiport) based on build flags, runtime devlink params, and hardware capabilities.
- Key symbols: capability gates such as `mlx5_eth_supported`, `mlx5_vnet_supported`, `mlx5_rdma_supported`, `is_dpll_supported`; device descriptor table `mlx5_adev_devices[]`; lifecycle APIs `mlx5_attach_device`, `mlx5_detach_device`, `mlx5_register_device`, `mlx5_unregister_device`, `mlx5_rescan_drivers_locked`.
- Dependencies/integration: uses `auxiliary_device_*`, `devlink` driverinit params, eswitch/switchdev state, multiport/LAG helpers, and `mlx5_devcom_comp_lock` for serialization across component reconfiguration.
- Risks/study notes: attach/rescan logic mixes support checks, enable checks, and suspend/resume callbacks; order matters because detach walks in reverse and resume reuses existing auxiliary devices; partial add failures are tolerated and logged, so callers must decide whether degraded function is acceptable.
