# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/phy.h`
Purpose: declarations for the local PHY abstraction used by the EMAC driver.

- Important symbols: `struct mii_phy_ops`, `struct mii_phy_def`, `struct mii_phy`, and exported helpers `emac_mii_phy_probe`, `emac_mii_reset_phy`, `emac_mii_reset_gpcs`.
- Dependencies: used by both `core.c` and `phy.c`; `struct mii_phy` embeds function pointers for host-provided MDIO reads/writes via `struct net_device`.
- Integration role: this header defines the old-style PHY control interface that the core driver can swap in regardless of specific PHY vendor.
- Risks: it duplicates concepts now handled by phylib; fields like `features`/`advertising` use legacy `SUPPORTED_*` and `ADVERTISED_*` bitmasks, so conversion is needed when bridging to modern ethtool APIs.
- Study notes: `mii_phy` is intentionally lightweight: state, MDIO accessors, negotiated parameters, and a selected `mii_phy_def`.
