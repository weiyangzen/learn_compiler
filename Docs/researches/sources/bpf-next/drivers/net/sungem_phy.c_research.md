# Research: sources/bpf-next/drivers/net/sungem_phy.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/sungem_phy.c`
Purpose: PHY support library for sungem MAC drivers, handling PHY identification, init/suspend sequences, autonegotiation setup, forced link modes, and link status decoding for multiple Broadcom and Marvell chips.

- Important symbols: MDIO helpers (`sungem_phy_read/write`), `reset_one_mii_phy()`, vendor-specific init/suspend/read functions, `struct mii_phy_ops` / `struct mii_phy_def` tables, and exported `sungem_phy_probe()`.
- Dependencies: generic MII register definitions, `linux/sungem_phy.h` for chip-specific register macros and `struct mii_phy`, OF access under `CONFIG_PPC_PMAC`, and MDIO callbacks supplied by the MAC driver.
- Integration role: `sungem_phy_probe()` resets a PHY, reads `MII_PHYSID*`, selects a definition from `mii_phy_table`, and leaves later control to the matched ops table.
- Risks: many init sequences are opaque “magic” register writes copied from firmware/Darwin comments; several comments explicitly note missing specs and uncertain behavior; link interpretation differs across copper/fiber-capable PHYs and depends on nonstandard registers.
- Study notes: distinguish three layers: generic MII helpers, vendor families (`genmii`, `bcm54xx`, `marvell`), and per-chip `mii_phy_def` registrations; `magic_aneg` hints that some PHYs need vendor-specific link interpretation beyond plain BMCR/BMSR.
