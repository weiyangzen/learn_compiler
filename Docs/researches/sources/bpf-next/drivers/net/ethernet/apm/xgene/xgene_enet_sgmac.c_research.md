# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.c`
- Purpose: SGMII-specific MAC/port implementation for the original X-Gene driver.
- Important symbols/config: SGMII MDIO helpers, autoneg/link polling, speed programming, flow-control setup, and exported ops tables `xgene_sgmac_ops`/`xgene_sgport_ops`.
- Dependencies/integration: selected for `PHY_INTERFACE_MODE_SGMII`; uses common indirect MAC access and ring/port helpers, plus delayed-work link polling when phylib is not driving the link.
- Risks/study notes: autoneg failure is logged but init continues; behavior branches heavily on `enet_id` and `mdio_driver`, so bugs can be mode-specific.
