# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/std_types.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/std_types.c`
- Purpose: mlx5-specific uverbs named ioctl definitions for standard object queries, currently PD query, device port query, and Data Direct sysfs path lookup.
- Important symbols/configuration: `UVERBS_HANDLER(MLX5_IB_METHOD_PD_QUERY)` returns `pdn`. `UVERBS_HANDLER(MLX5_IB_METHOD_QUERY_PORT)` fills `mlx5_ib_uapi_query_port` with switchdev/multiport metadata via `fill_switchdev_info()`, `fill_multiport_info()`, `fill_vport_icm_addr()`, and `fill_vport_vhca_id()`. `UVERBS_HANDLER(MLX5_IB_METHOD_GET_DATA_DIRECT_SYSFS_PATH)` exposes the sysfs path for the attached Data Direct device. The `DECLARE_UVERBS_NAMED_METHOD` / `ADD_UVERBS_METHODS` blocks register the ABI surface; `mlx5_ib_std_types_defs[]` chains it into the object tree.
- Dependencies: uverbs named-ioctl framework, mlx5 eswitch/vport APIs, and the Data Direct subsystem.
- Integration role: user ABI glue. It exports mlx5-specific metadata not present in generic verbs.
- Risks: output fields are capability/mode dependent; callers must inspect returned flags. Switchdev and multiport code paths are distinct and can return `-EOPNOTSUPP`/`-EINVAL` if environment assumptions do not hold.
- Study notes: read this as ABI definition first, implementation second; the `DECLARE_UVERBS_*` blocks define what userspace can legally pass/receive.
