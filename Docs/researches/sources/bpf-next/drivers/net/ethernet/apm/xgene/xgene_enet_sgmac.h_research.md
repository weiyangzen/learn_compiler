# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.h`
- Purpose: SGMII-specific constants and helper macros.
- Important symbols/config: internal PHY address/registers, link-speed extraction, autoneg/link bits, and exported ops externs.
- Dependencies/integration: consumed by `xgene_enet_sgmac.c` and indirectly by the main driver.
- Risks/study notes: compact map of the internal SGMII PCS/PHY protocol expected by this MAC block.
