# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/ib_virt.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_virt.c`
- Purpose: SR-IOV VF control surface for RDMA: link-state policy, per-VF counters, and node/port GUID programming.
- Important symbols: `mlx_to_net_policy()` / `net_to_mlx_policy()` translate between mlx5 HCA policy enums and netlink VF link-state values; `mlx5_ib_get_vf_config()` queries HCA vport context; `mlx5_ib_set_vf_link_state()` modifies the HCA vport policy and mirrors it into cached `vfs_ctx`.
- Stats/GUIDs: `mlx5_ib_get_vf_stats()` reads `query_vport_counter_out`; `set_vf_node_guid()` and `set_vf_port_guid()` update both hardware and `mdev->priv.sriov.vfs_ctx`; public dispatchers are `mlx5_ib_set_vf_guid()` and `mlx5_ib_get_vf_guid()`.
- Dependencies/integration: used through the SR-IOV ib_device ops table installed in `main.c` for PFs. Relies on mlx5 core vport context query/modify commands and SR-IOV private VF context cache.
- Risks: visible code does not validate `vf` bounds; it assumes RDMA core/callers provide a valid VF index. Cached `vfs_ctx` updates happen only on successful firmware operations, so stale cache is possible if other agents mutate state out of band.
- Study notes: this file is HCA-vport based, not MAD-based; it is the virtualization control counterpart to port/query logic in `main.c` and `mad.c`.
