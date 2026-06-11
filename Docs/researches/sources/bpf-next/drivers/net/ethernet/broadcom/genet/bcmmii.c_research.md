# Research: sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmmii.c

Source group: `group-002418-06c08590ed7e`
Grouped report: `Docs/researches/groups/group-002418-06c08590ed7e_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/bcmmii.c`
- Purpose: GENET MDIO/libphy integration and PHY-interface configuration. It handles PHY attach, port-mode programming, external/internal PHY power sequencing, and registration of the UniMAC MDIO child device.
- Important symbols/configuration: `bcmgenet_mac_config()` programs speed/duplex/pause into UniMAC and RGMII OOB control; `bcmgenet_mii_config()` maps `phy_interface_t` to `SYS_PORT_CTRL` and RGMII settings; `bcmgenet_mii_probe()` attaches the PHY and contains the explicit RGMII/RGMII_TXID reinterpretation quirk; `bcmgenet_mii_register()` instantiates an `mdio-bcm-unimac` platform device using the UniMAC MDIO register window.
- Dependencies: OF/ACPI PHY discovery, fixed-link helpers, Broadcom PHY flags (`brcmphy.h`), platform-data for the UniMAC MDIO driver, libphy connect/probe APIs, and core GENET register access helpers.
- Integration role: this file bridges platform firmware description to live PHY objects and keeps MAC-side port muxing synchronized with the negotiated PHY mode/state. The main driver relies on it during probe/open/close/resume.
- Risks: interface-mode handling is intentionally quirky for some RGMII cases, so future cleanup can easily break bootloader/device-tree compatibility; there are multiple discovery branches (DT fixed-link, DT phandle PHY, ACPI, preexisting `dev->phydev`), each with slightly different lifetime assumptions.
- Study notes: start with `bcmgenet_mii_init()`, `bcmgenet_mii_probe()`, and `bcmgenet_mii_config()`. Those three explain most of the PHY attachment model and the hardware mux programming.
