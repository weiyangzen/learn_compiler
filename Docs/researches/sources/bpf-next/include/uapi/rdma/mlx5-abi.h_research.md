# Research: sources/bpf-next/include/uapi/rdma/mlx5-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mlx5-abi.h`
Large mlx5 provider ABI covering ucontext allocation v1/v2, device-query extensions, CQ/SRQ/QP/WQ/AH payloads, packet pacing, CQ compression, RSS/TSO/striding RQ/sw parsing/tunnel-offload capability reports, mmap command IDs, clock-info layout, and flow-counter export data. It depends on generic verbs and mlx5-specific ioctl-verbs headers, and uses many comp-masks/flags for forward extension. Integration role is one of the richest provider-private ABIs in the tree; risks are high complexity, multiple extension points, many opaque hardware-tuned parameters, and strict stability requirements for both packed structs and enum values.
