# Research: sources/bpf-next/drivers/net/pcs/pcs-xpcs.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-xpcs.c`
**Purpose:** generic Synopsys DW XPCS library implementing phylink PCS ops, device identification, AN configuration/state handling, interface switching, EEE control, and object creation/destruction. **Important symbols/config:** compat tables map `phy_interface_t` to supported link modes, AN mode (`DW_AN_C73`, `DW_AN_C37_*`, `DW_2500BASEX`, `DW_10GBASER`), and optional PMA hooks; `xpcs_do_config()` programs AN/mode-specific registers; `xpcs_get_state*()` covers C73, SGMII, 1000BASE-X, and 2500BASE-X; `xpcs_create_*()` identify devices via MDIO IDs and enable clocks. **Dependencies/integration:** depends on MDIO, phylink, clocks, vendor helpers in companion files, and platform-provided `dw_xpcs_info` for preseeded IDs. **Risks/study notes:** mode handling is highly branchy and hardware-ID-sensitive; some devices disable polling and expect interrupts/quirks; soft reset necessity is tracked with `need_reset`, especially around SGMII mode transitions.
