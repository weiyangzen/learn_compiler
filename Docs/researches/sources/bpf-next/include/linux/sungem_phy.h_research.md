# Research: sources/bpf-next/include/linux/sungem_phy.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sungem_phy.h`
Purpose: shared PHY abstraction and register definitions for Sungem-era network drivers. Important symbols/config: `struct mii_phy_ops`, `struct mii_phy_def`, `struct mii_phy`, `sungem_phy_probe()`, PHY mode enum values, and many Broadcom/Marvell register/bit constants. Dependencies/integration: integrates with MDIO access supplied by the host driver (`mdio_read`/`mdio_write`) and with `net_device`/ethtool capability bits defined elsewhere. Risks/study notes: many register constants are vendor/model specific; the host must populate callbacks correctly; copper/fiber/SGMII distinctions are explicit and easy to mismatch.
