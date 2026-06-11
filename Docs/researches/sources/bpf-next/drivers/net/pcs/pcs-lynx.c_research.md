# Research: sources/bpf-next/drivers/net/pcs/pcs-lynx.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-lynx.c`
**Purpose:** NXP Lynx PCS phylink helper over MDIO. **Important symbols/config:** `lynx_pcs_*` ops implement in-band capability reporting, state readout for C22/C45/USXGMII, config for SGMII/BASE-X/USXGMII/10GBASER, and `link_up` forcing for non-inband SGMII; creation helpers exist for MDIO bus address or fwnode. **Dependencies/integration:** builds `struct phylink_pcs` around `struct mdio_device`; uses phylink helper APIs and MDIO C22/C45 accessors. **Risks/study notes:** USXGMII currently rejects non-inband AN; object lifetime depends on `mdio_device_get/put()` symmetry.
