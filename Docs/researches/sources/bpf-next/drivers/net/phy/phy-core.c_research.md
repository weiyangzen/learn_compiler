# Research: sources/bpf-next/drivers/net/phy/phy-core.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy-core.c`
- Purpose: low-level phylib utility layer for stringification, autoneg result resolution, DT-derived PHY policy, MMD access, register modify helpers, and paged-register access.
- Important symbols/config: `phy_speed_to_str`, `phy_duplex_to_str`, `phy_rate_matching_to_str`; `phy_fix_phy_mode_for_mac_delays` for RGMII delay normalization; `phy_interface_num_ports`; `phy_set_max_speed` plus `of_set_phy_supported`, `of_set_phy_eee_broken`, `of_set_phy_timing_role`; `phy_resolve_aneg_linkmode`, `phy_check_downshift`; `mmd_phy_read/write`, `phy_*_mmd`, `phy_modify*_mmd`, `phy_select_page`/`phy_restore_page`.
- Dependencies: `phy-caps.h` for capability lookup/clamping; MDIO core helpers like `__mdiobus_*`; optional OF parsing via `CONFIG_OF_MDIO`; driver callbacks `read_mmd`, `write_mmd`, `read_page`, `write_page`.
- Integration role: shared implementation used by higher-level state/config code in `phy.c` and `phy_device.c`; exports many symbols for PHY drivers and other net code.
- Risks: speed/string tables are tightly coupled to ethtool enums via `BUILD_BUG_ON_MSG`; MMD bounds checks/comments should be read carefully when using devad/regnum edge values; page helpers require strict save/restore pairing to avoid leaving the PHY on the wrong page.
- Study notes: this is the main helper file for “do one MDIO thing safely”; the locked vs unlocked naming convention (`phy_*` vs `__phy_*`) is important.
