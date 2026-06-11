# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.c

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.c`
Purpose: low-level hardware helpers for EEPROM/MAC address handling, MDIO/PHY access, autonegotiation, power saving, and post-link PHY tuning.
Important symbols/configuration: EEPROM presence/load paths, `atl1c_read/write_phy_core`, PHY debug/ext accessors, `atl1c_phy_reset/init`, `atl1c_power_saving`, and `atl1c_post_phy_linkchg`; many paths branch on `nic_type` and `hibernate`.
Integration role: this is the hardware-abstraction layer used by `atl1c_main.c` and `atl1c_ethtool.c`. Risks/study notes: EEPROM-exists semantics differ from `atl1e`; many descriptor/register fields are parsed without endian conversion on `__le32`, which is little-endian friendly but portability-sensitive; PHY setup is heavily silicon-revision specific.
