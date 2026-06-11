# Research: sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_cmds.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_cmds.h`
Defines mlx5 driver-namespace object, method, and attribute IDs for modern ioctl uverbs, including DevX, device memory, VAR/UAR/PP objects, flow matchers, steering anchors, flow actions, PD query, and device-specific query methods. It extends the generic `UVERBS_ID_NS_SHIFT` scheme from `ib_user_ioctl_cmds.h`. Integration role is the command-number vocabulary for mlx5-specific ioctl objects; risk is pure namespace ABI fragility, especially because userspace libraries hardcode these IDs.
