# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_dcb.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_dcb.c`
Purpose: DCBNL implementation for Sparx5 QoS trust, ingress classification mappings, and rewrite mappings. Important symbols: `sparx5_dcb_apptrust_policies` limits supported trust orders to empty/dscp/pcp/dscp+pcp; `sparx5_dcb_app_update()` rebuilds a `sparx5_port_qos` view from kernel DCB app tables and rewrite tables; DSCP mappings are replicated across all ports via `sparx5_dcb_ieee_dscp_setdel()`. Dependencies/integration: uses Linux DCB helpers (`dcb_getapp`, `dcb_setrewr`, etc.), shared QoS setters like `sparx5_port_qos_set()`, and per-port `dcbnl_ops`. Risks/study notes: DSCP classification/rewrite is treated as global even though API entrypoints are per-netdev; validation is strict on selector/protocol ranges; apptrust matching depends on selector order, not just set membership.
