# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.c`
Purpose: QoS scheduling-tree helpers for NIC hierarchy.

Important symbols/configuration: `mlx5_qos_is_supported()` gates on four QoS capabilities; node creation helpers distinguish leaf queue groups vs inner TSAR DWRR nodes; root creation uses hardcoded `MLX5_QOS_DEFAULT_DWRR_UID`.

Dependencies/integration: built on generic scheduling-element command helpers from `rl.c` and capability checks/macros.

Risks: capability validation is minimal but present; hierarchy/type assumptions are fixed to NIC scheduling and DWRR.

Study notes: this is a thin policy layer over firmware scheduling elements, not a full scheduler manager.
