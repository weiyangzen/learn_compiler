# Research: sources/bpf-next/include/uapi/fwctl/mlx5.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/fwctl/mlx5.h`
- Purpose: Mellanox/NVIDIA mlx5-specific FWCTL device-info schema.
- Important symbols/configuration: `struct fwctl_info_mlx5` returns bound firmware UID and enabled user-context capabilities.
- Dependencies/integration: pairs with `FWCTL_DEVICE_TYPE_MLX5` from `fwctl.h`; comments explain that the FWCTL FD is bound to an mlx5 firmware user context and command headers will be rewritten with that UID.
- Risks: userspace must understand that FWCTL mediates firmware security scope through UID/capability binding, not by passing arbitrary command headers.
- Study notes: unlike `cxl.h`, this header does not define RPC payload structs, only discovery metadata.
