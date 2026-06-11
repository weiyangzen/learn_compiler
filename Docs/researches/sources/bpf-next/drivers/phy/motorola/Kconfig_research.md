# Research: sources/bpf-next/drivers/phy/motorola/Kconfig

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/motorola/Kconfig`
Kconfig entries for two Motorola PHY drivers:
- `PHY_CPCAP_USB`: CPCAP PMIC USB PHY, depends on `USB_SUPPORT && IIO`, plus `USB_MUSB_HDRC || USB_MUSB_HDRC=n`, selects `GENERIC_PHY` and `USB_PHY`.
- `PHY_MAPPHONE_MDM6600`: GPIO-controlled MDM6600 modem USB PHY, depends on `OF && USB_SUPPORT && GPIOLIB`, selects `GENERIC_PHY`.

Integration role is build gating for the Motorola subtree. The CPCAP driver is coupled to both generic PHY and legacy USB PHY frameworks; the MDM6600 driver only exposes a generic PHY. Risk is mainly config coupling: CPCAP silently requires IIO and MUSB-oriented plumbing.
