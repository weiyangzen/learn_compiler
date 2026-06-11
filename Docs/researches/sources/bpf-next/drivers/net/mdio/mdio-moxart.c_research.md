# Research: sources/bpf-next/drivers/net/mdio/mdio-moxart.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-moxart.c`
Purpose: MOXA ART MDIO driver with clause 22 access and a simple bus-wide reset routine.

Important symbols/config: Control/data register masks, busy polling via fixed retry count, and `moxart_mdio_reset()` which scans all PHY addresses and sets `BMCR_RESET` where readable.

Dependencies/integration: Standard platform MDIO bus with all IRQ entries preset to `PHY_MAC_INTERRUPT` before `of_mdiobus_register()`.

Risks: Polling is coarse (`mdelay(10)` up to 5 times). Reset behavior is broad and unconditional across readable PHYs; on mixed buses this may be more intrusive than a typical bus reset.
