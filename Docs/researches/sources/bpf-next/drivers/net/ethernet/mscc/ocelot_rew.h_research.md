# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_rew.h

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_rew.h`
- Purpose: register and bitfield definitions for the REW (rewriter/egress modification) block, including VLAN rewrite, tagging, FCS handling, PCP/DEI QoS mapping, and PTP rewrite controls.
- Important symbols/config: `REW_PORT_VLAN_CFG_*`, `REW_TAG_CFG_*`, `REW_PORT_CFG_*`, `REW_PTP_CFG_*`, and `REW_RED_TAG_CFG_*`.
- Dependencies/integration: consumed by code that programs ES0/rewriter behavior; in this subset it is mainly contextual for flower VLAN push/mangle and PTP rewrite semantics.
- Study notes: this file is pure register metadata; no logic is present, so understanding it depends on cross-reading call sites that choose field values.
