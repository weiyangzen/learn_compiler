# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.c`
Purpose: local PHY support layer for legacy EMAC probing and control, including generic MII logic and a small table of vendor-specific init hooks.

- Important symbols: `emac_mii_phy_probe`, `emac_mii_reset_phy`, `emac_mii_reset_gpcs`, generic ops `genmii_setup_aneg`, `genmii_setup_forced`, `genmii_poll_link`, `genmii_read_link`, and PHY-specific init routines for CIS8201, Marvell 88E1111/1112, ET1011C, and AR8035.
- Dependencies: uses `struct mii_phy` / `struct mii_phy_def` from `phy.h`, raw MDIO access supplied by `core.c`, and Linux MII constants from `<linux/mii.h>`/`<linux/ethtool.h>`.
- Integration role: `core.c` uses this path when there is no modern `phy-handle`/phylib attachment path. It probes PHY IDs over MDIO, assigns a `mii_phy_def`, derives supported modes, and drives link negotiation through its own callback table.
- Risks: this is a parallel PHY stack beside phylib-based handling in `core.c`; mixed paths increase complexity. Several init functions write magic register values copied from firmware/u-boot comments. `emac_mii_reset_gpcs()` has SGMII-specific hardcoded register writes.
- Study notes: the driver supports two PHY worlds: old custom `mii_phy` probing here, and newer `phy_device`/MDIO bus registration in `core.c`. Keep those flows separate when reading.
