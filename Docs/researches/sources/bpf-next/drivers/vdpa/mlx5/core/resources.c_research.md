# Research: sources/bpf-next/drivers/vdpa/mlx5/core/resources.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/core/resources.c`
Resource allocator/executor for mlx5 vDPA: creates/destroys PDs, UCTXs, transport-domain objects, mkeys, control-VQ IOTLB state, and provides async command execution with completion-based throttling. Main integration points are `mlx5_vdpa_alloc_resources()`, `mlx5_vdpa_free_resources()`, and `mlx5_vdpa_exec_async_cmds()`, which the net driver and MR layer both depend on. Study notes: `uid` handling changes when `umem_uid_0` is supported, and async command issuance explicitly falls back to synchronous execution under external command pressure.
