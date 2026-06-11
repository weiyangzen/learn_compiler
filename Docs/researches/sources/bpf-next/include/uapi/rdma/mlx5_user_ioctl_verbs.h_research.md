# Research: sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_verbs.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_verbs.h`
Holds mlx5-specific data types used by ioctl verbs: flow-action flags/table/reformat enums, dmabuf registration flags, DevX async headers, DM/UAR/PP/VAR config enums, and `mlx5_ib_uapi_query_port`/`mlx5_ib_uapi_reg`. Purpose is semantic payload definition for the ioctl command IDs declared in the companion file. Risks are mostly around opaque hardware concepts exposed directly to userspace and the need to preserve exact field layouts for async/event channels and query responses.
