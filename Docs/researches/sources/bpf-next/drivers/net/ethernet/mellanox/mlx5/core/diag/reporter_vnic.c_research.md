# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.c`
- Purpose: devlink health reporter for vNIC-environment diagnostics, mainly counters and optional ICM consumption.
- Key symbols: `mlx5_reporter_vnic_diagnose_counters`, `mlx5_reporter_vnic_create/destroy`, helper `mlx5_reporter_vnic_diagnose_counter_icm`, reporter ops `mlx5_reporter_vnic_ops`.
- Dependencies/integration: uses `QUERY_VNIC_ENV`, `NIC_CAP`, `VHCA_ICM_CTRL` registers, devlink health reporter API, and per-capability gating before emitting fields.
- Risks/study notes: `mlx5_cmd_exec_inout` return value for `query_vnic_env` is ignored here, so output may reflect stale/zeroed stack data on command failure; ICM lookup for other vports depends on translating vport to VHCA ID.
