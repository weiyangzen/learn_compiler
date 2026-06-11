# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_hw.c`
- Purpose: low-level hardware support for the original X-Gene driver: ring manager programming, indirect MAC/stat/PCS access, MDIO/PHY hookup, GMAC control, and common port ops.
- Important symbols/config: ring setup (`xgene_enet_setup_ring`), indirect accessors (`xgene_enet_wr_mac`, `xgene_enet_rd_mac`, `xgene_enet_rd_stat`), PHY connect/MDIO registration, and exported ops tables `xgene_gmac_ops`, `xgene_gport_ops`, `xgene_ring1_ops`.
- Dependencies/integration: central glue between `xgene_enet_main.c`, phylib, the ring manager, and MAC-specific code; many helpers branch on DT vs ACPI and on `mdio_driver`.
- Risks/study notes: many hardware transactions poll with very short fixed retry counts; flow-control/stat logic includes documented errata workarounds; this file is the key bridge between abstract driver ops and raw register sequences.
