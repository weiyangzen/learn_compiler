# Research: sources/bpf-next/drivers/phy/broadcom/Kconfig

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/Kconfig`
- Purpose: Broadcom PHY driver menu and symbol definitions for multiple USB/PCIe/SATA families.
- Important configuration: each symbol maps a platform family to `GENERIC_PHY`; some also select `EXTCON`, `MFD_SYSCON`, `PHYLIB`, or `SOC_BRCMSTB`. Defaults are enabled for certain Broadcom arch configs.
- Integration role: top-level build/visibility control for all Broadcom PHY sources in this subset.
- Risks: several symbols have complex dependency expressions, especially MDIO/PHYLIB-based PCIe/USB3 drivers; compile coverage can differ a lot from runtime coverage.
- Study notes: useful map from source file to Kconfig symbol, especially `PHY_BCM_SR_USB`, `PHY_BCM_SR_PCIE`, `PHY_NS2_PCIE`, `PHY_NS2_USB_DRD`, and `PHY_BRCM_SATA`.
