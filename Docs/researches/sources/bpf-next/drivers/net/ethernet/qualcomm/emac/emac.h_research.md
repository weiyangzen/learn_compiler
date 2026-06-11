# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac.h`
Purpose: central register map, bitfields, constants, stats layout, and adapter structure for the EMAC driver family. Important symbols are the many MMIO offsets, interrupt/status masks, SGMII v2 shared offsets, `struct emac_stats`, `struct emac_irq`, and `struct emac_adapter`. Dependencies include `emac-mac.h`, `emac-phy.h`, and `emac-sgmii.h`, making this the shared ABI surface for the local driver sources. Study notes: many submodules rely on exact field layout in `struct emac_adapter`; changing it has broad blast radius.
