# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/rgmii.c`
Purpose: platform driver for the RGMII bridge block used by some EMAC instances for PHY interface selection, speed selection, and optional shared MDIO routing.

- Important symbols: `rgmii_attach`, `rgmii_detach`, `rgmii_set_speed`, `rgmii_get_mdio`, `rgmii_put_mdio`, `rgmii_probe`, `rgmii_dump_regs`.
- Configuration: mode validation and FER bit programming depend on `phy_interface_t`; `has-mdio` OF property and `ibm,rgmii-axon` compatibility enable MDIO-routing support.
- Dependencies: register/instance declarations from `rgmii.h`, EMAC debug macros, OF/platform APIs, and `phy_modes()` stringification from the PHY framework.
- Integration role: `core.c` attaches an EMAC input to one RGMII bridge, then uses this block to switch speed and serialize MDIO ownership when multiple EMACs share the bridge.
- Risks: MDIO routing holds the same mutex across `get_mdio`/`put_mdio`, so callers must be paired correctly. Mode mapping accepts `PHY_INTERFACE_MODE_MII` by aliasing it to GMII-style enable bits, which is hardware-specific.
- Study notes: this is not a full MAC/PHY driver; it is a shared control block that gates signals between EMAC and external PHYs.
