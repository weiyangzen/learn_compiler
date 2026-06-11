# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_hw.c

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_hw.c`
Purpose: low-level hardware routines for `atl1e`: EEPROM/VPD access, MAC address loading, MDIO PHY access, PCIe init, autoneg advertisement, PHY reset/init, and device reset/init.
Important symbols/configuration: reversed EEPROM existence semantics (`0` means present), `atl1e_read/write_phy_reg`, `atl1e_phy_setup_autoneg_adv`, `atl1e_phy_commit/init`, `atl1e_reset_hw`, and `atl1e_init_hw`. Integration role is the hardware backend used by the unshown `atl1e_main.c` and the visible ethtool hooks.
Risks/study notes: `atl1e_write_eeprom()` is a stub that always returns success, so `ethtool -E` appears nonfunctional in this subset; PHY init is patch-heavy and literal-value driven; and reset/MDIO flows are timeout-based with limited recovery beyond logging.
