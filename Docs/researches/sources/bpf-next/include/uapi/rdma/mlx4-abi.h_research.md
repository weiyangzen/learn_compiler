# Research: sources/bpf-next/include/uapi/rdma/mlx4-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mlx4-abi.h`
Mellanox mlx4 provider ABI exposes ucontext versions, CQ/SRQ/QP/WQ/RSS payloads, RSS capability structs, and extended query-device additions like TSO/core-clock offset support. Important symbols are `MLX4_IB_UVERBS_ABI_VERSION`, `MLX4_USER_DEV_CAP_LARGE_CQE`, `mlx4_ib_create_qp_rss`, and `mlx4_uverbs_ex_query_device_resp`. Integration role is provider-private queue/mmap metadata layered on generic verbs; risks are supporting multiple historical ABI versions and maintaining exact packed/aligned layouts across architectures.
