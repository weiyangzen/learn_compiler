# Research: sources/bpf-next/drivers/vdpa/mlx5/net/mlx5_vnet.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/net/mlx5_vnet.c`
Primary mlx5 vDPA net driver: auxiliary-bus probe, `vdpa_mgmtdev_ops`, `vdpa_config_ops`, queue/CQ/QP/UMEM lifecycle, control-VQ handling via `vringh`, steering setup, link-state propagation, map/MR transitions, suspend/resume, and vendor stats. Important symbols to anchor on are `struct mlx5_vdpa_virtqueue`, `mlx5_vdpa_set_status()`, `setup_vq_resources()` / `teardown_vq_resources()`, `mlx5_cvq_kick_handler()`, `mlx5_vdpa_change_map()`, and the queue-group/ASID plumbing into MR management. This file is highly stateful and risk-heavy: queue state transitions, `DRIVER_OK` semantics, control-VQ side effects (MAC/MQ/VLAN), resumable vs teardown paths, and map changes all cross locks/workqueues/hardware state, so tracing one lifecycle end-to-end is the best study approach.
