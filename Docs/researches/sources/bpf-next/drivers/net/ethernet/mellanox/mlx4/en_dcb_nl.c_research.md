# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_dcb_nl.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_dcb_nl.c`
- Purpose: DCB netlink control plane for mlx4 Ethernet, covering CEE/IEEE ETS, PFC, app priority, max-rate scheduling, and QCN.
- Important symbols/configuration: exported ops tables `mlx4_en_dcbnl_ops` and `mlx4_en_dcbnl_pfc_ops`; validation/config helpers `mlx4_en_ets_validate()` and `mlx4_en_config_port_scheduler()`; QCN mailbox layout structs and `ieee_getqcn/setqcn/getqcnstats` handlers.
- Dependencies/integration: consumes `dcbnl`, `fw_qos.h`, and firmware command helpers such as `mlx4_SET_PORT_general`, `mlx4_SET_PORT_PRIO2TC`, `mlx4_SET_PORT_SCHEDULER`, and congestion-control opcodes.
- Risks/study notes: many operations are gated by capability bits and current DCBX mode; driver state is mirrored in `priv->cee_config`, `priv->ets`, `priv->maxrate`, and `priv->cndd_state`; scheduler/QCN programming loops per traffic class and assumes exact firmware mailbox field semantics.
