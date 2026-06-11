# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-meson-gxl.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-meson-gxl.c`
Purpose: Amlogic GXL MDIO mux switching between external MDIO and an integrated PHY.

Important symbols/config: Register definitions in `ETH_REG2/3/4`, internal PHY power-up sequence in `gxl_enable_internal_mdio()`, and fixed child IDs 0/1. It programs a hard-coded internal PHY ID `EPHY_GXL_ID`.

Dependencies/integration: Generic mux framework plus a required enabled reference clock `ref`.

Risks/study notes: The internal PHY ID must align with the matching PHY driver expectations; that coupling is mentioned in code comments. Much simpler than the G12A version because no dynamic PLL registration is involved.
